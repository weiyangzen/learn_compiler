## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is a macro-only hardware register field map for AMD DCN 3.0.2 display/audio blocks. It defines `__SHIFT` and `__MASK` constants for MMIO bitfields, not behavior. The visible portion spans several subsystems: Azalia/HDA audio, `DCHUBBUB`, VM request/context registers, `HUBP0`/`HUBPREQ0`/`HUBPRET0`, cursor registers, and perfmon blocks, then starts the mirrored `HUBP1` definitions.

Important symbol families:
- Azalia audio/HDA: `AZALIA_*`, `AZF0STREAM*`, `AZF0INPUTENDPOINT*`, codec root/function/power/CRC/memory power fields. These describe audio stream indexing, codec capability/control, CRC/debug, DMA snoop/isochronous settings, and per-stream/input-endpoint register access.
- Hubbub / memory fabric: `DCHUBBUB_*`, `DCN_VM_*`, `VM_REQUEST_PHYSICAL`, `SURFACE_CHECK*`, `VTG*`, `FMON_*`. These cover request arbitration, watermark programming, timeout detection, CRC/perf measurement, VM page-table contexts 0-15, security levels, and frame-buffer/AGP/HBM aperture programming.
- Plane/request path: `HUBP0_*`, `HUBPREQ0_*`, `HUBPRET0_*`, `CURSOR0_0_*`. These encode surface format/tiling, viewport geometry, TTU/QoS, flip control, VM/TLB settings, prefetch/vblank/nominal timing knobs, detile/read-line control, cursor surface/address/position, and DMDATA sideband transport.
- Perf monitoring: `DC_PERFMON5_*` and `DC_PERFMON6_*` expose counter selection, run/stop gating, interrupt status, and counter readback for hubbub/hubp-adjacent monitoring blocks.

Dependencies and integration role:
- These macros depend on matching register-address headers and the driver’s register read/modify/write helpers; by themselves they only describe field layout.
- `addressBlock:` comments partition the macros by hardware IP block instance, which is how DC code usually selects the correct base/register set for a given pipe, stream, or perf block.
- Repeated namespaces (`HUBP0`, `HUBP1`, `AZF0STREAM8-15`, `VM_CONTEXT0-15`) show per-instance replication; call sites must pair the right instance-specific register offset with the right mask/shift family.

Risks visible in this chunk:
- No type safety or semantic validation: wrong block pairing or wrong instance macro still compiles.
- Heavy repetition increases copy/paste misuse risk, especially across nearly identical `VM_CONTEXT*`, `HUBP*`, and `DC_PERFMON*` families.
- Some fields are security/power/VM critical (`*_TMZ*`, `*_SEC_LVL*`, `DCN_VM_FAULT_*`, memory power controls); incorrect programming could break protected-surface handling, VM fault reporting, or low-power transitions.
- Partial-chunk limitation: this view shows field definitions only, so actual usage patterns, register addresses, and any helper abstractions are outside the evidence here.

Study notes:
- Pattern is uniform: `FOO__BAR__SHIFT` gives bit position; `FOO__BAR_MASK` gives the bitmask. That makes it easy to reconstruct field width and packing rules.
- The most useful way to read this file is by `addressBlock` and by repeated register families rather than linearly.
- For reverse-mapping driver behavior, start from high-value clusters in this chunk: `DCN_VM_CONTEXT*` for address translation, `DCHUBBUB_ARB_*` for bandwidth/watermarks, `HUBPREQ0_*TTU*` for fetch scheduling, and `HUBPREQ0_DCSURF_*` / `CURSOR0_0_*` for plane state programming.
