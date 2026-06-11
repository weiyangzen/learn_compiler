# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_1_sh_mask.h

Source group: `group-001515-81a325e90d55`
Grouped report: `Docs/researches/groups/group-001515-81a325e90d55_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_1_sh_mask.h`

- Purpose: bitfield definition header for AMD OSS 3.0.1 registers. Every macro encodes a field mask and shift using the `REG__FIELD_MASK` / `REG__FIELD__SHIFT` pattern.
- Important symbols/configuration: major register families are `IH_*` (interrupt handler/ring buffer), `SEM_*` (mailbox/virtualization/error control), `SRBM_*` (system register bus manager, reset/debug/firewall/perf), `SDMA0_*` / `SDMA1_*` plus `GFX`/`RLC0`/`RLC1` context registers, and `HDP_*` / `HDP_XDP_*` (host data path, cache, P2P, flush, mailbox).
- Dependencies: this file is only useful when paired with register-offset definitions and MMIO helpers; the intended usage is standard bitfield packing/unpacking such as `(value << ...__SHIFT) & ..._MASK`.
- Integration role: it is low-level ABI data for programming GPU hardware blocks, especially interrupt setup, SDMA rings and IBs, virtualization/VF state, soft reset and debug/error reporting, HDP cache/flush controls, and performance counters.
- Risks: there is no type safety or validation, so using the wrong field width, writing reserved bits, or mixing masks from a different ASIC revision can silently program incorrect hardware state. The repeated SDMA0/SDMA1 and GFX/RLC register families also make copy/paste mistakes easy.
- Study notes: read it by prefix rather than linearly. `*_RB_*` controls ring buffers, `*_IB_*` indirect buffers, `*_VF_*` / `*_ACTIVE_FCN_ID` virtualization state, `*_PERF*` counters, and `*_STATUS*` debug/idle signals. One visible anomaly is `HDP_DEBUG0__HDP_DEBUG__SHIFT` / `HDP_DEBUG1__HDP_DEBUG__SHIFT` without companion masks, which suggests some fields are whole-register or generator-produced special cases.
