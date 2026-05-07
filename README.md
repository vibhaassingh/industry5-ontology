# Industry 5.0 Operational Ontology

The shared vocabulary [Kerning AI](https://kerningai.eu) uses to model real operations — kitchens, factories, hotel floors, automotive lines — as one connected graph.

Most "operational data" today lives in dozens of incompatible silos: PMS, ERP, MES, BMS, sensors, spreadsheets, the foreman's notebook. The promise of Industry 5.0 — software working alongside operators — is impossible without a shared schema that all of those sources can settle into. That's what this ontology is.

We're publishing the ontology because:
- Customers integrating us deserve to see the model their data lands in
- Partner systems need a stable target to map against
- The wider Industry 5.0 ecosystem is healthier if at least one open ontology exists

## What's here

- [`schema/`](./schema) — versioned ontology files (`*.ttl` / `*.jsonld`). Source of truth.
- [`examples/`](./examples) — small, real-shaped sample instances showing how operational data lands in the ontology.
- [`docs/`](./docs) — design notes, FAQs, modelling rationale (added as we accumulate it).

## Verticals covered

| Vertical | Status |
|---|---|
| Hospitality (kitchen + service ops) | Active |
| Manufacturing (line + asset + work order) | Active |
| Cold chain (compliance trail) | Draft |
| Automotive line ops | Backlog |

## Status

- Pre-1.0 — expect the schema to evolve
- Versioned: every breaking change → new directory under `schema/v0.X/`
- Backwards-compatible additions are added in place

## How we use this

Every Kerning AI deployment — every customer tenant — lands its data into this ontology before any AI agent runs over it. The ontology is the unit of integration; the agents are the unit of value.

## Contributing

Real-world friction is the most useful contribution. If you've integrated a system that didn't fit cleanly, open an issue with: the system, the data shape that didn't fit, what would've.

For schema PRs:
- Additions: PR welcome
- Renames or breaking changes: open a discussion first

## License

CC-BY 4.0 for the ontology files. Apache 2.0 for code in `examples/`. See [LICENSE](./LICENSE).

## About Kerning AI

Kerning AI is the operational intelligence platform from [Hemco Group](https://hemcogroup.com). Industry 5.0, on the floor.

→ [kerningai.eu](https://kerningai.eu)
