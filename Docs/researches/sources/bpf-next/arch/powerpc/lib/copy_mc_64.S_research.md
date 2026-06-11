# Research: sources/bpf-next/arch/powerpc/lib/copy_mc_64.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/copy_mc_64.S`
Machine-check-tolerant copy routine `copy_mc_generic`, intended to return the exact remaining byte count when faults happen. It uses `EX_TABLE`-annotated load/store blocks, escalates down to byte-wise copying on error, and preserves/restores a large nonvolatile register set for the wide-copy path. Integration role is resilient memory copy for poison/error scenarios; risk is entirely in precise recovery accounting and register unwind correctness.
