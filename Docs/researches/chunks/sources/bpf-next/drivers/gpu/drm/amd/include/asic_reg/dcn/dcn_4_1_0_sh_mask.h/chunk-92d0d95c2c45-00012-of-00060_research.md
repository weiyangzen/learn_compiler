## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for OTG timing-generator blocks. The visible portion starts mid-`OTG1` definitions, then covers complete-looking repeated blocks for `OTG2`, and much of `OTG3` before truncating inside `OTG3_OTG_DRR_CONTROL`.

Important symbols are field macros named as:

- `<REG>__<FIELD>__SHIFT`
- `<REG>__<FIELD>_MASK`

The visible register groups cover timing, blank/sync intervals, trigger controls, force-count controls, flow control, stereo/interlace state, pixel readback, status counters, snapshot controls, vertical interrupts, CRC windows/data/readback, static-screen control, 3D structure control, global sync/update lock, GSL sync, DRR timing, DTO constants, request/update status, P-state, and spare registers.

The `OTG1`, `OTG2`, and `OTG3` groups are structurally repeated with per-instance prefixes. Many masks use 15-bit coordinate/count fields such as `0x00007FFFL` and paired high-half fields such as `0x7FFF0000L`; several status/control registers expose single-bit event, clear, enable, mask, and interrupt-type fields. Full-width fields use `0xFFFFFFFFL`, and high control bits commonly use `0x80000000L`.

There are no functions, structs, includes, or executable logic in this chunk. The dependency direction is outward: AMD DRM/DC display code can include this header to compose or extract MMIO register fields using these masks and shifts. The header’s integration role is ABI/binary-tooling-relevant because these constants encode hardware register layout for DCN display timing generator programming; incorrect values would directly affect register writes, interrupt handling, CRC capture, update locking, VRR/DRR timing, and display synchronization.

Risks are mostly data accuracy and consistency risks. Because the same layout is repeated across OTG instances, copy/generated drift could silently break only one pipe. The visible file also contains a likely hardware-name spelling quirk, `OTG_DRR_CONTOL2`, which consumers must match exactly if the register name is generated that way. The chunk boundary starts after an incomplete line and ends mid-definition, so this view cannot confirm header guards, includes, all OTG instances, or whether later definitions complete cleanly.

Study notes: treat this as register-map source of truth, not hand-authored logic. When reading users of these macros, check whether code pairs `_MASK` and `_SHIFT` through common register helpers. For behavioral understanding, group fields by register purpose: timing setup (`H_TOTAL`, `V_TOTAL`, blank/sync), runtime status (`OTG_STATUS*`), update synchronization (`UPDATE_LOCK`, `GLOBAL_CONTROL*`, `GSL*`), validation/debug (`CRC*`, pixel readback), and variable refresh behavior (`DRR*`, `V_TOTAL_*`).
