# Research: sources/bpf-next/drivers/memory/tegra/tegra210-mc.h

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra210-mc.h`
- Purpose: Tegra210 memory-controller register definitions not already covered by generic `mc.h`, mainly latency-allowance and arbitration-related offsets.
- Important symbols: `MC_LATENCY_ALLOWANCE_*` registers for many clients, plus EMEM arbitration/PTSA/DHYST registers such as `MC_EMEM_ARB_TIMING_RFCPB`, `MC_PTSA_GRANT_DECREMENT`, and `MC_EMEM_ARB_DHYST_*`.
- Dependencies: includes local `mc.h`, so these offsets extend the generic Tegra MC core rather than forming a standalone driver API.
- Integration role: used by Tegra210 MC/EMC code when programming per-client latency allowance and memory arbitration parameters during bandwidth or timing updates.
- Risks: header is purely numeric definitions, so correctness depends entirely on matching TRM values; no type safety or namespacing beyond macros.
- Study notes: several offsets line up with client `.regs.la.reg` fields in `tegra210.c`, so the two files should be read together.
