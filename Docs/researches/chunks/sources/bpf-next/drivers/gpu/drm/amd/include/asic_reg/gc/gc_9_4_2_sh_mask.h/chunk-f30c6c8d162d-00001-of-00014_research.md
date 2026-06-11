## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is the beginning of an AMDGPU hardware register bitfield header for the GC 9.4.2 graphics block. It defines C preprocessor constants for register field shifts and masks, guarded by `_gc_9_4_2_SH_MASK_HEADER`. The file contains no executable code, structs, functions, or inline helpers; its role is ABI/hardware-description support for register programming elsewhere in the AMD DRM driver.

Important symbols are the repeated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. The visible register groups cover several address blocks:

- `didtind`: DIDT/EDC power and throttling controls for SQ, DB, TD, and TCP blocks, including `DIDT_*_CTRL0`, `CTRL1`, `CTRL2`, `CTRL3`, stall pattern registers, MPD scale factors, throttle controls, EDC status, EDC stall delays, overflow counters, rolling power delta, event counters, and PCC perf counters.
- `gc_cpdec`: command processor decode/status registers, including `CP_CPC_STATUS`, `CP_CPC_BUSY_STAT`, `CP_CPF_STATUS`, `CP_BUSY_STAT`, `CP_STAT`, `CP_ME_CNTL`, `CP_MEC_CNTL`, queue/ROQ/STQ/MEQ availability and pointer fields, scratch registers, instruction pointers, and privilege violation status.
- `gc_cppdec`: command processor programming/control registers, including EOP wait timing, UTCL1 controls/errors, ring buffer base/control/read/write pointer registers, interrupt enable/status registers, VMID/priority fields, doorbell ranges, and fatal error controls.

The naming convention is the main integration contract. Driver code can combine these constants with register addresses from companion headers to construct read-modify-write operations, for example by shifting a value by `*_SHIFT` and masking with `*_MASK`. Full-width fields use `0xFFFFFFFFL`; narrow fields encode exact hardware bit positions. The `L` suffix makes these long integer constants, which is typical in generated AMD register headers.

There are no explicit `#include` dependencies in this chunk. Its consumers are expected to include it alongside GC 9.4.2 register offset headers and AMDGPU register access macros. Because this is a hardware-description header, correctness depends on matching the silicon register specification exactly.

Risks and sharp edges:

- Any incorrect mask or shift silently programs the wrong hardware bit, potentially affecting GPU reset, command submission, interrupts, power throttling, or fault handling.
- Many blocks share nearly identical layouts with different prefixes, such as `DIDT_SQ_*`, `DIDT_DB_*`, `DIDT_TD_*`, and `DIDT_TCP_*`; copy/paste or generation errors are easy to miss.
- Some names appear hardware- or generator-derived, including apparent typos like `SEMAPOHRE`; these may be intentional ABI names and should not be “cleaned up” without checking generated-source provenance.
- This chunk ends mid-definition at `CP_INT_STATUS_RING2__GENERIC0_INT_STAT__SHIFT`, so the file is incomplete in the prompt. Do not assume the guard closure or later registers from this partial view.

Study notes: treat this file as a generated register schema, not hand-written logic. Useful review is mechanical: verify each `_MASK` corresponds to its `_SHIFT` and field width, compare repeated block layouts for intended differences, and trace consumers that use CP interrupt, ring buffer, doorbell, and DIDT/EDC macros because those affect core GPU scheduling, fault reporting, and power behavior.
