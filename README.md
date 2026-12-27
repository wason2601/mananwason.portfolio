# Manan Wason · Product Manager

Portfolio site: https://wason2601.github.io/mananwason.portfolio/

One static page (`index.html`) with real company logos, Simple Icons for tools, and the cover of each case study linking to its full PDF in `cases/`. The old page addresses (`/shipped`, `/experience`, `/skills`, `/recognition`, `/case-studies`, `/education`) redirect to the matching section.

## Libraries (vendored in `js/`, no CDN)

- GSAP 3.15 with ScrollTrigger, SplitText and Flip: heading reveals, case-study filter
- Lenis 1.3: smooth scrolling, synced to ScrollTrigger
- Motion 15 (mini + spring): spring hover and press
- ninja-keys 1.2: the ⌘K / Ctrl+K command menu
- anime.js 3.2: hero entrance, counting launch figures, email underline
- View Transitions API: the theme switch

A seasonal touch runs in December (light snow, a tree mark) and January (a sparkle mark, one small confetti burst). All motion switches off for visitors who turn on reduced motion.
