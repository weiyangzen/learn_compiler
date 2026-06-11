## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h` (chunk)

This chunk is a generated-style register bitfield header for AMD GC 11.0.3. It contains only preprocessor constants, mainly `__SHIFT` and `__MASK` macros, which describe how driver code packs and unpacks MMIO register fields. There is no executable logic here; the file is a hardware description layer.

Important visible symbol groups:
- `CP_HQD_*`: compute queue / HQD control, dequeue, EOP, context-save, AQL, error, and scheduler state. These define queue management fields such as `CP_HQD_HQ_SCHEDULER0__*`, `CP_HQD_EOP_CONTROL__*`, `CP_MQD_CONTROL__*`, and `CP_HQD_ERROR__*`.
- `TCP_WATCH*`: address watchpoint/debug registers with address high/low and control fields (`VMID`, `MODE`, `VALID`).
- `GDS_*`: GDS partitioning and reset control, including per-VMID base/size, GWS allocation windows, OA masks, context-switch counters, and memory clean/reset paths.
- `RAS_*`: signature capture controls and per-block signature registers, likely for reliability/debug instrumentation.
- `GUS_*`: arbitration/QoS/credit/timing knobs for IO and DRAM request paths, plus counters and error status. The repeated `GROUP0..GROUP5` fields indicate tunable per-priority-class arbitration.
- `DB_*`, `PA_SC_*`, `CB_*`, `TA_*`, `COHER_*`: depth-buffer, scissor/clip, color target masks, coherence destination, and related graphics-pipeline control fields.

Dependencies and integration role:
- Syntactically, this header depends only on the C preprocessor.
- Semantically, it is meant to be paired with register address definitions and register read/write code elsewhere in the AMDGPU stack; this file provides the field layout, not the register offsets or accessors.
- This is ABI/tooling-relevant in the hardware sense: the constants encode the contract between kernel driver code and GC 11.0.3 registers. Any mismatch changes programmed bit positions on real hardware.

Risks in this chunk:
- Many fields are duplicated across closely related registers (`*_CONTROL`, `*_STATUS`, `*_RESET*`, `*_PRI_*`), so copy/paste or generation mistakes would be hard to spot manually.
- Numerous `UNUSED`, `RSRV`, and `RESERVED_FIELD_*` macros are exposed; consumers must avoid writing undocumented bits unless explicitly required.
- Address fields use different granularities (`BASE_256B`, plain `BASE_ADDR`, shifted low/high splits), so callers must respect alignment assumptions when composing addresses.
- The chunk ends mid-definition (`PA_SC_VPORT_SCISSOR_9_BR`), so this is not a complete view of the file.

Study notes:
- The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives bit position; `REGISTER__FIELD_MASK` gives the raw mask.
- Read this file by subsystem, not linearly: `CP_HQD` for compute queues, `GDS` for shared data storage, `GUS` for memory/IO arbitration, `DB/PA_SC/CB` for graphics pipeline state.
- For driver analysis, the most behaviorally important areas in this chunk are `CP_HQD_*` and `DB_*`, because they directly affect queue execution and depth-buffer/render behavior.
