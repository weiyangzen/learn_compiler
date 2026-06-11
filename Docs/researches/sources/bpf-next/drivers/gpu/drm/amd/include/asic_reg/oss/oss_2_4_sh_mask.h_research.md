# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_4_sh_mask.h

Source group: `group-001513-28e82009398d`
Grouped report: `Docs/researches/groups/group-001513-28e82009398d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_4_sh_mask.h`

Purpose: bitfield mask/shift definitions for OSS 2.4 registers. This is the operational companion to `_d.h`: it tells software how to pack and unpack register values.

Important symbols/configuration:
- IH programming fields: ring-buffer enable/size/writeback, interrupt enable, status/perf fields, VMID/PASID LUT entries.
- SEM/SRBM control fields: mailbox routing, idle/busy status, soft reset bits, debug snapshot bits, firewall/read-error attribution, perfmon selects, VF/virtualization bits.
- SDMA0/SDMA1 fields: ucode access, power/clocking, queue ring/IB setup, context/preemption, doorbells, VM/APE1, watermarks, perfmon, freeze/debug, EDC, status decoding.
- HDP/HDP_XDP fields: tiling/address config, cache flush/invalidate, host/sideband mailboxing, MEMIO transactions, P2P BAR windows, debug/status latches.
- Naming convention is consistent: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.

Dependencies:
- Requires `_d.h` offsets to identify the target register and often `_enum.h` values to populate encoded fields correctly.
- Consumer code must perform its own read-modify-write logic; no helpers are defined here.

Integration role:
- Enables exact register programming for engine bring-up, ring management, interrupt routing, reset/error handling, perf capture, virtualization controls, and HDP/P2P configuration.
- Serves as the closest visible source to the hardware contract: these constants define field width, alignment, and ownership boundaries.

Risks:
- This file is easy to misuse because many fields share generic names like `ADDR`, `VALUE`, `ENABLE`, or `SIZE`; correctness depends on pairing with the exact register.
- Mirrored SDMA0/SDMA1 and RLC/GFX queue fields increase the chance of subtle wrong-engine writes.
- Numerous status/error masks expose multi-source fault attribution; partial decoding can hide the real failing requester.
- Reserved/debug-only/XDP fields should be treated conservatively; writing undocumented combinations may have non-obvious hardware effects.
- Alignment-sensitive fields (`*_ADDR_LO` shifted by 2 or 5, ring offsets excluding low bits) imply callers must provide pre-aligned addresses/sizes.

Study notes:
- The file is most useful when read alongside a single subsystem at a time; IH, SRBM, SDMA, and HDP each form coherent mini-APIs.
- Repeated patterns reveal hardware structure: `MASK` gives field width, `SHIFT` gives insertion point, and many address fields encode naturally aligned pointers.
- For reverse engineering behavior, status and error registers are especially informative because their bit names expose internal pipeline stages and requesters.
