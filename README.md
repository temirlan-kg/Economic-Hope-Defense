# Economic Hope & Defense

An interactive data visualization website about the link between the European defense industry and economic development in Germany.

University project at TH Nürnberg Georg Simon Ohm
Course: Data Motion / Interaction (Mirko Schramm), Summer Semester 2026

**Live website:** https://temirlan-kg.github.io/economic-hope-defense/
**English version:** https://temirlan-kg.github.io/economic-hope-defense/?lang=en

## About the Project

European countries, and Germany in particular, are investing more in defense than they have in decades. Germany alone plans around €152 billion by 2029. Most reporting looks at this from a political or military angle. We wanted to look at it from an **economic** angle.

**Our question:** Can rising defense spending become a driver for the German economy, and who actually benefits from it?

**Our idea:** Instead of a long report, we tell the story with data, step by step. The website takes users through eight chapters, from the big picture in Europe to German budgets, technologies, companies and start-ups. Maps and charts change while scrolling, and users can explore the data themselves: they can click on countries, switch between different views of the same numbers and guess values in a quiz before the real data is revealed.

**Our goal:** To make a complex economic topic easy to understand for a broad audience, and to show both sides. The website does not only present the opportunities of the boom, but ends with a critical chapter on its risks, such as debt, skills shortages and dependence on other countries.

The project combines the two topics of the course: **Data Motion**, telling stories with animated data, and **Data Interaction**, letting users explore data on their own.

## Sections

- **Hero**: Animated HUD-style intro with a pulsing protective shield over a small city skyline, intercepting incoming bombs from both sides.
- **Overview**: Scrollytelling intro with a choropleth map of Europe showing defense spending in 2024. While scrolling, the map focuses on Germany, then on the five leading defense nations (Germany, France, the United Kingdom, Italy and Poland), and finally on Germany, France and the United Kingdom as centres of the new DefTech start-up scene. A country menu opens detail views with each country's top 3 companies.
- **Europe's Response**: Four key figures on the European defense boom (SAFE loans, NATO target, planned investments until 2035, share of European companies), shown as glowing circle segments with an animated wave background.
- **Technology**: Five clickable cards on the most in-demand fields of modern defense: drones, AI & software, cyber defense, New Space and ammunition.
- **Politics**: A toggle with three views (absolute billions of euros, share of GDP, growth) showing German defense spending until 2029 compared to the EU-27.
- **Market & Access**: An interactive estimation quiz on the hurdles German DefTech startups face. Users guess and then see the real values, set against an animated cyber network background.
- **Companies**: A bubble chart comparing eleven German and international players in four categories: traditional defense, defense pivot, tech & software and DefTech startups. Matching bubbles are highlighted while scrolling through the text.
- **Survey**: A carousel with five results from the Bitkom DefTech Survey 2026, shown as grouped, horizontal and stacked bar charts.
- **Downside: Risks & Open Questions**: A deliberately critical ending with four cards on debt financing, skills shortage, dependence on other countries and whether the boom will last.

## Features

- Dark / light mode
- Language switch German / English (German is the default; add `?lang=en` to the URL to open the English version directly)

## Tech Stack

- Vite (build tool and dev server)
- D3.js and TopoJSON (interactive map of Europe)
- Highcharts (bubble chart and politics chart)
- Scrollama and IntersectionObserver API (scroll triggers)
- HTML5 Canvas (animated backgrounds)
- Vanilla JavaScript (ES modules) and CSS variables for dark/light mode

## Run Locally

The website is live at the link above. To run it on your own machine (requires Node.js and npm):

```bash
git clone https://github.com/temirlan-kg/economic-hope-defense.git
cd economic-hope-defense/defense-konjunktur
npm install
npm run dev
```

The local dev version then runs at http://localhost:5173.

Build and deploy to GitHub Pages:

```bash
npm run build
npm run deploy
```

## Team

- Temirlan Anarkulov
- Semanur Asalioglu

## Note on Development

The technical implementation was created with the help of AI-assisted coding tools. Concept, editorial selection, data research, content structure and critical review of all results are the authors' own work.
