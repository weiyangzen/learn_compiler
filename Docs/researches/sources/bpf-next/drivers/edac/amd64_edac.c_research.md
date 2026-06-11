# Research: sources/bpf-next/drivers/edac/amd64_edac.c

Source group: `group-001278-0dc5896f3241`
Grouped report: `Docs/researches/groups/group-001278-0dc5896f3241_research.md`

## `sources/bpf-next/drivers/edac/amd64_edac.c`
- Purpose: main EDAC driver for AMD/Hygon memory controllers across multiple generations, from K8 DCT-based controllers through Zen UMC and GPU/HBM variants. It discovers hardware, decodes ECC/MCE/SMCA error reports, maps addresses back to csrows/channels, and exposes EDAC MC instances.
- Important symbols/configuration: `ecc_enable_override` can force-enable ECC on older systems; `scrubrates[]` implements bandwidth-to-register mapping; `per_family_init()` selects ops and hardware IDs by family/model; three ops sets exist: `dct_ops`, `umc_ops`, and `gpu_ops`.
- Dependencies: x86 CPU-family matching, AMD northbridge helpers, PCI config space, SMN access, MSRs, MCE/SMCA decode callbacks, optional GHES exclusion (`ghes_get_devices()`), and EDAC core MC/PCI registration. Debug builds add sysfs debug and hardware injection attributes.
- Integration role: one EDAC MC instance is probed per AMD NB node via `probe_one_instance()`. Older families register `decode_bus_error()` and optionally a generic EDAC PCI control; Zen-era families register `decode_umc_error()`. Hardware-topology decoding is split between DCT-era address translation and UMC/GPU channel extraction.
- Risks: this file is highly generation-specific and stateful. Address decoding includes interleave, hoist, spare, and GPU node-ID fixups; mistakes here misattribute errors. `ecc_enable_override` mutates hardware reporting state and must later restore BIOS settings. Debug injection paths disable caches globally and poke NB array registers, which is inherently invasive.
- Study notes: the core pattern is `family/model -> ops -> register harvest -> ECC capability check -> layer sizing -> EDAC registration`. For comprehension, treat DCT-era and UMC/GPU-era flows as separate architectures sharing only the EDAC front-end.
