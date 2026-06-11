# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_srv.c

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_srv.c`
- Purpose: central DMUB service implementation: ASIC/backend selection, firmware metadata parsing, region/memory layout calculation, hardware initialization/reset, queueing and executing commands, waiting/polling, GPINT operations, inbox synchronization, outbox access, and high-level power/state helpers.
- Important symbols/configuration: `dmub_srv_hw_setup()` maps `enum dmub_asic` to register tables and function pointers; static globals hold mutable DCN32/DCN35/DCN42 register tables. Memory layout constants define window bases/sizes (`DMUB_CW*`, `DMUB_REGION*`, stack/context/mailbox/state sizes). `dmub_srv_hw_init()` constructs CW/region mappings, ring buffers, outbox0 trace view, boot options, and reset release. Service paths support both framebuffer inbox1 and register inbox0 command interfaces.
- Dependencies/integration/risk/study notes: this is the integration hub for all DMUB backend files and relies on many opaque types/macros from `dmub_srv.h`, ring-buffer helpers, command definitions, and OS primitives like `udelay`. Risks: very large backend switch with copy-heavy setup, many optional callbacks, mixed mutable/static global register-table state, and subtle queue accounting for reg inbox0 batching and wraparound.
