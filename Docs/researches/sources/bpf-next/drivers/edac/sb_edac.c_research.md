# Research: sources/bpf-next/drivers/edac/sb_edac.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/sb_edac.c`
- Purpose: large Intel server-memory EDAC driver supporting Sandy Bridge, Ivy Bridge, Haswell, Broadwell, and Knights Landing. It discovers memory-controller PCI functions, builds DIMM topology, decodes MCE addresses into memory locations, and reports EDAC events.
- Important symbols/config:
  - Core abstractions: `struct sbridge_info` holds per-CPU-family callbacks/tables; `struct sbridge_pvt` carries discovered PCI devices, DIMM geometry, and mirroring/lockstep state; `struct sbridge_dev` groups PCI devices per IMC/socket.
  - CPU-family support is selected through `sbridge_cpuids[]` and family-specific PCI-device tables/binders (`*_mci_bind_devs()`).
  - Topology discovery:
    - `get_dimm_config()` / `__populate_dimms()` read MTR/MCMTR/RAS state and fill `dimm_info`.
    - `get_memory_layout()` walks SAD/TAD/RIR tables and logs the address-routing layout.
    - KNL has a special `knl_get_dimm_capacity()` path because DIMM sizes are inferred indirectly.
  - Error decode:
    - `sbridge_mce_check_error()` filters usable memory MCEs.
    - `sbridge_mce_output_error()` classifies severity and invokes address decoding.
    - `get_memory_error_data()` walks SAD -> TAD -> RIR to find socket/HA/channel/rank and some DDR4 row/column details.
  - Module lifecycle: `sbridge_get_all_devices()` acquires all required PCI devices, `sbridge_register_mci()` registers one `mem_ctl_info` per IMC, and MCE decode chain registration happens after successful probe.
- Dependencies: x86 CPU-ID matching, MCE notifier chain, PCI config-space reads across many devices/functions, EDAC MC core, GHES ownership checks, and platform-specific address-decoder knowledge baked into register tables/macros.
- Integration role: this is both hardware-discovery code and runtime error-decoder for Intel server IMCs; other subsystems feed it MCEs, and it feeds EDAC.
- Risks:
  - Very high complexity and extensive file-global state (`sbridge_edac_list`, shared buffers `sb_msg*`), so concurrency/reentrancy analysis matters.
  - Address decode is architecture- and mode-dependent; mirroring, lockstep, channel hashing, close/open-page modes, and KNL special cases all alter interpretation.
  - Some decode/report paths intentionally fall back to partial information when exact channel/DIMM mapping is impossible.
- Study notes: treat it as three layers: PCI inventory/binding, DIMM/layout discovery, and MCE address decode. KNL is effectively a separate subdriver living in the same file.
