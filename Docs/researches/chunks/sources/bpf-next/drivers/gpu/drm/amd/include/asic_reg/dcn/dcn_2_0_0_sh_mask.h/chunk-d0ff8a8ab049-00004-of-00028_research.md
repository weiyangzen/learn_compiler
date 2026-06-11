## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h` (chunk `d0ff8a8ab049-00004-of-00028`)

This chunk is a pure register-field definition header for AMD DCN 2.0.0 display hardware. It exposes `__SHIFT` and `__MASK` macros for MMIO bitfields across several IP blocks, so driver code can pack/unpack register values without hardcoding bit positions. The chunk is declarative only: no functions, types, or control flow.

Important visible macro families:
- `MMHUBBUB_*`, `MCIF_*`, `DMU_IF_*`, `DC_PERFMON4_*`: memory-hub / writeback / perf counter control, reset, latency counting, and client IDs.
- `AZ*`, `AZALIA_*`, `AZF0STREAM*`, `AZF0ENDPOINT*`, `AZF0INPUTENDPOINT*`, `DC_PERFMON5_*`: HDA/Azalia audio stream, codec endpoint, controller, CRC, DMA, power, and perfmon fields.
- `DCHUBBUB_*`, `DCN_VM_*`, `VM_REQUEST_PHYSICAL`, `DC_PERFMON6_*`: display hubbub arbitration, VM contexts 0-15, fault handling, security levels, CRC/debug, timeout detection, and return-path DCC config.
- `HUBP0_*`, `HUBPREQ0_*`: HUBP/HUBPREQ surface config, tiling, viewport, request sizing, VM/TLB state, flip/queue control, pacing/TTU/QoS, and address programming.

Dependencies and integration role:
- These macros depend on companion register-address definitions elsewhere; by themselves they only describe field layout.
- Naming strongly implies the standard call-site pattern: compose register values as `(val << ...__SHIFT) & ...__MASK`, and decode status fields with mask/shift pairs.
- `addressBlock:` comments partition the header by hardware sub-block, which helps correlate call sites with DCN units such as MMHUBBUB, HDA/Azalia, DCHUBBUB, HUBP, and HUBPREQ.
- Because fields cover VM, TMZ/security, DCC compression, clocks, resets, and perf counters, this header sits on the ABI boundary between DRM driver code and display hardware.

Risks visible in this chunk:
- High copy/paste risk: perfmon blocks (`DC_PERFMON4/5/6`), audio stream instances (`AZF0STREAM0..15`), endpoint instances, and VM contexts (`0..15`) are mechanically repeated; off-by-one or wrong-prefix use at call sites is easy.
- Many fields are control-sensitive: clock gating, soft reset, memory power, VM fault defaults, TMZ/security level, and DCC enable bits can cause hangs, blank display, or security regressions if misprogrammed.
- Several status/ack/clear fields likely require exact write semantics; mixing `STATUS`, `ACK`, and `CLEAR` bits is a common bug source.
- The chunk begins mid-definition (`__SHIFT 0xa`), so it is not a self-contained view of the file.

Study notes:
- Treat this as generated hardware metadata, not handwritten logic.
- Read by subsystem: audio (`AZALIA_*`), hubbub/VM (`DCHUBBUB_*`, `DCN_VM_*`), plane fetch (`HUBP0_*`, `HUBPREQ0_*`), then perf/debug (`DC_PERFMON*`, `CRC`, `FMON`).
- Security-relevant fields worth extra attention are `*_TMZ_*`, `*_SEC_LVL_*`, `*_PROTECTION_FAULT_*`, and VM aperture/default-address controls.
- Scheduling/bandwidth tuning centers on `ARB_*`, watermark, TTU, QoS, and request-size macros.
- Surface programming centers on address, pitch, tiling, viewport, flip, and DCC/TMZ control macros in `HUBP0_*` and `HUBPREQ0_*`.
