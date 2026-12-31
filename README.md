# Agency Agent Skills

Small, practical skills that teach an AI agent (Claude Code, Codex, Cursor) to do real agency work for local businesses: audit a website, fix a booking funnel, write Meta Ads copy, humanize cold email, and design a local-business website that does not look AI-generated.

Built from real outreach and client work at a small agency — dental clinics, salons, restaurants, home services, and law firms. Every rule here exists because ignoring it cost a reply, a booking, or a client.

## The skills

| Skill | What it does | Say this |
|---|---|---|
| [website-audit](skills/website-audit/SKILL.md) | Audits a local-business website for booking, trust, and mobile problems | "Audit this clinic website: <url>" |
| [booking-funnel](skills/booking-funnel/SKILL.md) | Finds where bookings leak and designs the fix | "Why is nobody booking on this site?" |
| [meta-ads-copy](skills/meta-ads-copy/SKILL.md) | Writes Meta Ads copy that sounds local, not corporate | "Write 3 ad angles for a salon January offer" |
| [cold-email](skills/cold-email/SKILL.md) | Writes and humanizes cold outreach | "Humanize this cold email" |
| [local-website-design](skills/local-website-design/SKILL.md) | Design rules so agent-built sites stop looking generic | "Design a homepage for a dental clinic" |

## Install

### Claude Code

```bash
git clone https://github.com/thesamgouri-sudo/agency-agent-skills.git
cp -r agency-agent-skills/skills/* ~/.claude/skills/
```

Restart Claude Code. The skills load automatically when your request matches them, or invoke one by name.

### Codex

```bash
git clone https://github.com/thesamgouri-sudo/agency-agent-skills.git
cp -r agency-agent-skills/skills/* ~/.codex/skills/
```

### Cursor / other agents

Copy the skill folder you want into your project (for example `.cursor/skills/`), or paste the `SKILL.md` content into your agent's rules/instructions file. Each skill is a single self-contained Markdown file — no dependencies, no scripts to trust.

### Install only one skill

```bash
git clone https://github.com/thesamgouri-sudo/agency-agent-skills.git
cp -r agency-agent-skills/skills/website-audit ~/.claude/skills/
```

## How to use

You do not call these like commands. You ask in plain words and the agent picks the right skill:

- "Audit https://example-clinic.com — what is stopping patients from booking?"
- "Our salon gets profile views but no bookings. Check the funnel."
- "Write Meta ad copy for a roofing company after a storm, local tone, no hype."
- "Humanize this cold email: <paste draft>"
- "Design a homepage for a Manchester physio clinic. Real photos, sober colours, booking first."

Good input gives good output: share the real URL, the city, the service, and what a booking is worth. The skills tell the agent to verify facts on the live site and never invent reviews, prices, or results.

See [examples/prompts.md](examples/prompts.md) for copy-paste prompts.

## Principles

1. **Verify, never invent.** No fake reviews, no fake results, no made-up prices.
2. **Booking first.** Every page answers: what, where, how much trust, how to book.
3. **Specific beats polished.** One true observation beats ten adjectives.
4. **Local tone.** Write like a person in that city, not a corporation.
5. **Short.** Owners read on phones, between customers.

## Contributing

Issues and pull requests welcome. The most valuable contribution is a rule learned from real client work, with the story of what went wrong without it.

## License

MIT. See [LICENSE](LICENSE).
