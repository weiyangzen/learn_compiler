# Research: sources/bpf-next/drivers/soc/renesas/renesas-soc.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/renesas/renesas-soc.c`
Purpose: Early SoC identification for older Renesas families not handled by the newer generic RZ SYSC path.

Important symbols/configuration: Static `renesas_family` and `renesas_soc` tables map DT root compatibles to family names and expected IDs. `renesas_ids[]` describes alternate chip-ID sources (`bsid`, `prr`, `r9a07g0xx-sysc`, `r9a09g011-sys`). `renesas_soc_init()` matches the root compatible, maps chip-ID registers or hardcoded fallback addresses, extracts revision formatting per ID source, validates expected IDs, prints detection, and registers a `soc_device`.

Dependencies/integration: Runs at `early_initcall`, depends on root DT compatibility and optional ID-provider nodes.

Risks/study notes: This path and `rz-sysc.c` both register SoC identities but cover different platforms. Revision decoding is per-source and special-cases broken PRR values for R-Car M3-W ES1.1/ES1.3. The fallback to hardcoded physical register addresses is legacy-sensitive.
