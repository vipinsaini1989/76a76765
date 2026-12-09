---
name: "Vipin Saini"
title: "Senior Software Engineer"
company: "Shiprocket"
location: "Gurugram, India"
avatar: "images/1526207208128.png"
resume: "Vipin-Saini-CV.pdf"
contact:
  email: "vipinsaini1989@gmail.com"
links:
  - label: "LinkedIn"
    url: "https://www.linkedin.com/in/vipin-saini-76a76765"
  - label: "GitHub"
    url: "https://github.com/vipinsaini1989"
skills:
  - category: "Languages"
    items: ["TypeScript", "JavaScript (ES6+)", "Python", "Go"]
  - category: "Frontend"
    items: ["React.js", "Next.js", "Angular (v9-v19)", "HTML5", "CSS3/SCSS", "Tailwind CSS", "Material UI", "GraphQL"]
  - category: "State Management"
    items: ["Redux", "NgRx", "Zustand", "Context API"]
  - category: "Architecture"
    items: ["Module Federation (micro-frontends)", "Web Components", "Standalone Components"]
  - category: "Backend"
    items: ["Node.js", "REST APIs", "Frappe (Python)", "Vue.js", "Kafka", "MongoDB", "MySQL"]
  - category: "Mobile & Testing"
    items: ["Ionic", "Jasmine", "Karma"]
  - category: "Analytics"
    items: ["GA4", "MoEngage", "Meta (Facebook/Instagram) events", "Funnel instrumentation", "Recharts dashboards"]
  - category: "Build/CI"
    items: ["Vite", "esbuild", "Webpack", "Jenkins", "Docker"]
  - category: "Agentic AI"
    items: ["Claude CLI", "Copilot CLI", "Agent-based workflows", "Tool & skill integrations", "Multi-step orchestration", "Multimodal LLM pipelines (GPT-4o vision)", "Embedding search + LLM re-ranking"]
experience:
  - role: "Senior Software Engineer"
    company: "Shiprocket"
    companyUrl: "https://www.shiprocket.in/"
    period: "03/2021 - Present"
    location: "Gurugram"
    description: "ZOP | D2C Ecommerce Platform | 150K+ orders/month | 200+ brands. Joined as Software Engineer; promoted to Senior Software Engineer in 2024."
    highlights:
      - heading: "RocketLinks"
        description: "Built RocketLinks from kickoff to launch in ~6 weeks (Sep to mid-Oct 2026; 485 sellers signed up, 89 live in under 2 months) - a mobile-first social-commerce platform of three apps (React.js seller app, Next.js buyer storefront, Next.js marketing site). Owned the full frontend architecture: component library, shared libraries and Zustand state management across all three apps; wrote the initial Golang APIs before handing them over to a dedicated backend engineer (see Projects)."
        link: "https://rocketlinks.in/"
      - heading: "afora.in"
        description: "Shipped ZOP's flagship multi-brand storefront, rebuilt on Next.js (SSR, Redux Toolkit, GraphQL, Shopify backend) instead of Shopify Liquid for better SEO and performance - live for a GPay campaign, ~55K page views in the last 30 days; 33 brands live so far on a low-maintenance architecture that lets new brands be added continuously."
        link: "https://afora.in/"
      - heading: "zop.in UI revamp"
        description: "Built the full UI revamp of the zop.in storefront (Shopify Liquid) end to end - every page redesigned to present the catalogue in a more modern, engaging way and increase time on site; in UAT, going live Dec 2026."
        link: "https://www.zop.in/"
      - heading: "Micro-frontend platform"
        description: "Architected the Module Federation micro-frontend platform - designed the React shell app, defined host/remote module contracts and shared-dependency strategy, authored org-wide conventions for module-exposure and versioning, and guided adoption across engineering teams."
      - heading: "Per-brand storefronts (*.afora.in)"
        description: "Leading the build of a per-brand subdomain storefront (Next.js + Redux Toolkit, GraphQL, Shopify as commerce backend) delivering quick-commerce-as-a-service with 2 hr/4 hr hyperlocal delivery; live for fitfeast.afora.in (300 orders in first month) and peesafe.afora.in, with sanfe and blur-india lined up next. Key challenge: multi-tenant data isolation across brand subdomains while reusing the existing ZOP backend."
        link: "https://fitfeast.afora.in/"
      - heading: "Shared web component"
        description: "Built an Angular web component (shared header/sidebar) adopted by 6 of 10 Shiprocket webapps, eliminating duplicate development effort and cross-team code-sync overhead."
      - heading: "Code review & deployments"
        description: "Serve as L1 code reviewer and deployment lead on weekly rotation - overseeing code review through production deployment across 5 repos, 8 teams, and 13+ engineers."
      - heading: "Angular 14 → 19 migration"
        description: "Resolved standalone-component breaking changes and replaced Webpack with Vite + esbuild - cutting build time from 3-4 minutes to 20-30 seconds (8-10x faster)."
      - heading: "Performance"
        description: "Boosted Lighthouse performance score by 25% via lazy image loading, LCP prefetching, defer/async scripts, and shimmer-based CLS reduction - directly improving customer retention during Google/Facebook ad campaigns."
      - heading: "State architecture"
        description: "Managed Redux and NgRx state architecture across multiple product surfaces."
      - heading: "Mentoring & CI/CD"
        description: "Mentored 3 engineers, conducted code reviews, championed development best practices, and maintained Jenkins CI/CD pipelines for automated build and deployment."

  - role: "Full Stack Developer"
    company: "IoTReady"
    companyUrl: "https://iotready.co/"
    period: "02/2018 - 02/2021"
    location: "Bengaluru"
    highlights:
      - heading: "Social Alpha (Tata Trusts)"
        description: "Built a React web application for the Social Alpha incubator - a community platform for posting, solving, and expert-validating real-world problems."
      - heading: "Social Alpha backend"
        description: "Developed the backend using the Frappe framework (Python + Vue.js) for scalable content delivery and content management."
      - heading: "Mobile apps"
        description: "Built Ionic mobile apps for Meghshala NGO (rural teacher-education platform) and Joovv (light-therapy control app)."

projects:
  - name: "RocketLinks"
    url: "https://rocketlinks.in/"
    context: "Shiprocket"
    period: "Sep 2026 - Present"
    description: "Mobile-first platform for small sellers who used to sell by sharing product photos on WhatsApp: they upload a photo or paste an existing product link (e.g. Amazon), and the platform generates a polished product page and a custom branded storefront they share with their audience. Built all three apps: a React.js seller app (dashboard, products, orders, disputes, payouts - app.rocketlinks.in), a Next.js buyer storefront (e.g. vinaya.rocketlinks.in), and a Next.js marketing site, with Zustand for state management on a Golang backend. Sellers fulfil orders themselves or ship through Shiprocket. Instrumented all three apps with GA4, MoEngage and Meta events to track the full acquisition funnel across web, WhatsApp, Facebook and Instagram. Shipped with spec-driven development: specs drove both the implementation (almost entirely written by Claude Code) and the testing. Live since mid-Oct 2026: 485 seller sign-ups and 89 live sellers in under 2 months (sign-ups +134% month over month); sellers get their first order a median of 17 hours after signing up. Now building phase 2 to onboard non-GST sellers."
    tech: ["React.js", "Next.js", "Zustand", "Golang", "GA4", "MoEngage", "Claude Code"]
  - name: "AI Listing Generator (RocketLinks)"
    url: "https://rocketlinks.in/"
    context: "Shiprocket"
    description: "Designed and built the photo-to-listing pipeline end to end. Each product photo is screened with OpenAI's moderation API, then GPT-4o (vision) writes the title, description and a rough category. An approximate-nearest-neighbour embedding search narrows Shopify's ~1-2K product categories to the 20 closest, and the LLM picks the final category - returning a ready-to-publish title, description and Shopify category. Live on rocketlinks.in, with zero seller complaints about titles, descriptions or categories in the first 2 months."
    tech: ["OpenAI moderation API", "GPT-4o vision", "Embeddings", "ANN search"]
  - name: "Pulse - RocketLinks analytics dashboard"
    context: "Shiprocket"
    description: "Built the internal dashboard 8 business stakeholders use to run RocketLinks, replacing data scattered across ELK, GA4 and MoEngage with one view. Covers orders (value, AOV, delivered/cancelled/refunded), the seller onboarding funnel (sign-up → store details → GST → bank → live, with median time per stage and time to first order), and analytics - all filterable by date range with change vs the previous period."
    tech: ["React.js", "Recharts", "Go APIs"]
  - name: "Shopify Data Export/Import App"
    description: "React app (MongoDB backend) for exporting/importing store data sheets on Shopify. Started as a weekend MVP using Claude Code AI agents and replaced a $200/month third-party tool for ZOP - now scaling from an internal tool toward a sellable product (in testing)."
    tech: ["React", "MongoDB", "Claude Code"]

education:
  - degree: "M.Tech"
    school: "Hindustan University"
    period: "2011 - 2013"
    location: "Chennai"
  - degree: "B.Tech"
    school: "MDU, Rohtak"
    period: "2007 - 2011"
    location: "Haryana"
---

Senior Frontend Engineer with 7+ years of experience building scalable, high-quality web applications using React and TypeScript, now working increasingly full stack (Golang APIs, LLM pipelines) through AI-assisted, spec-driven development. Specialized in micro-frontend architecture (Module Federation), state management (Redux, NgRx, Zustand), performance optimization, and build tooling modernization. Led cross-functional engineering teams - overseeing code review to production deployment across 5 repos, 8 teams, and 13+ engineers. Currently building RocketLinks (AI-powered seller onboarding), the afora.in Next.js storefront, and the zop.in UI revamp at a 150K+ orders/month D2C ecommerce platform.
