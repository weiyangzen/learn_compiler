## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This chunk is a generated-style AMD DCN 4.2.0 register offset header. It defines preprocessor constants mapping symbolic register names to MMIO/register indices, plus paired `_BASE_IDX` constants, almost uniformly `2`, for AMD display driver register access macros.

Important visible symbol groups:

- `ixAZALIA_*`: indexed Azalia/HD-audio codec input pin controls and parameters near `0x777a`-`0x7f0c`.
- `regDC_PERFMON[0-7]_*`: repeated display performance counter blocks with control, state, current value, high/low counter registers.
- `regDOMAIN*_PG_*`, `regDCPG_*`, `regDC_IP_REQUEST_CNTL`: display power-gating domain configuration/status and interrupt controls.
- `regDMCUB_*`: large DMCUB microcontroller register area, including region offsets/top addresses, interrupt/status/ack registers, inbox/outbox rings, scratch registers, GPINT data, timer, fault addresses, memory/security controls, and register mailbox messages.
- `regMCIF_WB_*`, `regMMHUBBUB_*`: writeback buffer manager, MMHUBBUB warmup, watermark, clock/reset, VMID/security, memory power, and status controls.
- `regAZ*`, `regAZALIA_*`, `regAZF0STREAM*`, `regAZF0ENDPOINT*`, `regAZF0INPUTENDPOINT*`: display audio stream/controller/codec endpoint register offsets.
- `regDCHUBBUB_*`, `regDCN_VM_*`: hubbub memory arbitration, VM aperture/location, security levels, fault handling, page-table contexts `0..15`, CRC/debug, watermark and p-state controls.
- `regHUBP[0-2]_*`, `regHUBPREQ[0-2]_*`, `regHUBPRET[0-1]_*`, `regCURSOR0_[0-1]_*`: per-pipe HUBP/HUBPREQ/HUBPRET/cursor register maps for display surfaces, viewports, surface addresses, flips, TTU/QoS, VM, prefetch, timing parameters, cursor metadata, and per-pipe debug/power controls.

The file has no executable logic in this chunk. Its dependency surface is the C preprocessor: downstream AMDGPU/DC code includes it to bind register-access helper macros or register tables to ASIC-specific numeric offsets. The visible comments preserve address block names and base addresses, which are useful for correlating symbols to hardware blocks, but the actual consumed API is the `#define` namespace.

Integration role: this header is ABI/binary-tooling-relevant because these constants determine which hardware registers the kernel driver reads or writes for DCN 4.2.0 display, audio, memory hub, VM, power, interrupt, and microcontroller operations. A wrong value can silently target the wrong register.

Risks and maintenance notes:

- The chunk begins and ends mid-file, so include guards, license, earlier/later blocks, and any generated provenance are not visible.
- Constants are dense and repetitive; manual edits are high risk. Changes should come from the same register-generation source used for the surrounding AMD ASIC headers.
- `_BASE_IDX` consistency matters for indirect/register-base access helpers. Most visible definitions use `_BASE_IDX 2`; a stray different value would be significant.
- Repeated per-instance blocks show predictable offset spacing, for example HUBP/HUBPREQ instances `0`, `1`, and `2`; validation should compare generated deltas rather than spot-check isolated lines.
- Register gaps are intentional-looking in several blocks, so missing numeric continuity alone is not evidence of an error.

Study notes: read this as a hardware map, not a driver algorithm. The most useful way to navigate it is by prefix: `DMCUB` for display microcontroller messaging/faults, `DCHUBBUB`/`HUBP`/`HUBPREQ` for display memory fetch and timing, `DCN_VM` for display VM contexts, `AZALIA`/`AZF0*` for display audio, and `DC_PERFMON*` for instrumentation.
