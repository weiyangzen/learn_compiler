# Chunk Research: chunk_dde6b5611f88_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 7080-9439

## Scope Summary

This chunk is part of a generated AMD MMHUB 1.7 shift/mask header. It contains preprocessor constants only: no functions, types, local variables, branches, or executable statements. The macros define bit-field shifts and masks for DAGB register blocks used by the AMDGPU MMHUB driver when composing or decoding MMIO register values.

The range starts in the tail of `DAGB3_FATAL_ERROR_STATUS3`, then finishes late `DAGB3` diagnostic/performance/L1TLB helper registers. It fully covers the `addressBlock: mmhub_dagb_dagbdec4` block, exposed with `DAGB4_*` macro prefixes. It then starts `addressBlock: mmhub_dagb_dagbdec5` and covers early `DAGB5_*` read-side definitions through the first field of `DAGB5_RD_ADDR_DAGB_LAZY_TIMER0`.

Within the requested lines there are 2,185 `#define` entries: 1,092 `__SHIFT` constants and 1,093 `_MASK` constants. The one-mask excess is caused by chunk boundaries: line 7080 begins with remaining masks from a prior register, while line 9439 ends after only the first shift of the next register.

## APIs And Data Surface

The exported API is a generated set of C preprocessor names with the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Driver code includes this header together with `mmhub_1_7_offset.h`: the offset header supplies `regDAGB*` register addresses, and this chunk supplies field packing and extraction constants for those addresses.

Major macro groups visible in this chunk:

- `DAGB3` tail: final fatal-error status masks, FIFO empty/full status, read/write credit-full status, three perf-counter configuration registers, perf-counter low/high/result control registers, L1TLB register read/write controls, and reserve registers.
- Complete `DAGB4` block: 16 read clients, read global controls, read address/output DAGB controls, read virtual-channel controls, read pending and credit/status registers, 16 write clients, write global/address/data/output DAGB controls, write virtual-channel controls, write pending and credit/status registers, snoop override controls, delay/misc control registers, fatal-error controls/status, FIFO/credit status, perf counters, L1TLB register access, and reserve registers.
- Partial `DAGB5` block: 16 read clients, read global/GMI/address/output DAGB controls, read clock-gating controls, L1TLB and ATCVM read clock-gating controls, and `DAGB5_RD_ADDR_DAGB_MAX_BURST0`.

Common field schemas repeat across clients and virtual channels. `RDCLI*` and `WRCLI*` entries expose virtual-channel selection, TLB-credit checking, urgency thresholds, max/min bandwidth controls, OSD limiter enable, and max OSD fields. Read/write VC controls expose max bandwidth, max burst, lazy timer, and limiter fields. Clock-gating registers expose delay/hysteresis plus soft-stall and light-sleep override bits. Pending/status registers generally provide a single wide `BUSY`, `EMPTY`, `FULL`, or `RESERVE` field.

## Control Flow And Programming Model

There is no direct C control flow in this chunk. The implied control flow is the standard register-programming path:

1. `mmhub_v1_7.c` includes `mmhub/mmhub_1_7_offset.h` and `mmhub/mmhub_1_7_sh_mask.h`.
2. Runtime MMHUB code selects a register address from the companion offset header, such as `regDAGB4_RDCLI0`.
3. Callers pack field values by shifting with the matching `__SHIFT` constant and constraining or clearing bits with the matching `_MASK`.
4. Readback paths decode status, pending, credit, fatal-error, and perf-counter values with the same masks and shifts.

The generated order is hardware-register order, not an algorithmic order. For each register comment, shifts normally appear first and masks follow. The complete `DAGB4` block mirrors earlier and later DAGB instances, which allows higher-level code or generated tables to treat DAGB instances as repeated hardware units while using instance-specific macro prefixes.

## State Represented

The macros describe hardware state in MMHUB DAGB data path arbitration and diagnostics:

- Client arbitration and QoS state: per-read-client and per-write-client virtual channel, urgency, bandwidth, OSD, and TLB-credit settings for clients 0-15.
- Read/write DAGB behavior: enable bits, jump-ahead/self-init controls, `WHOAMI`, jump mode, per-output and per-client max-burst/lazy-timer fields, and write data DAGB routing/credits.
- Virtual-channel behavior: per-VC max bandwidth, burst, lazy timer, limiter, and shared/level controls for read and write channels.
- Credit and pending state: TLB, return, data, misc, OSD, atomic FIFO, ask/go/global-send/TLB/OARB/OSD/DBUS pending bits, FIFO empty/full flags, and read/write credit-full flags.
- Clock/power gating state: CGTT clock controls for read/write, L1TLB read/write, and ATCVM read/write paths, including on delay, off hysteresis, soft-stall override, and light-sleep override fields.
- Error and diagnostic state: fatal-error control/clear/status registers with address, client ID, tag, VF/VFID, operation, TMZ, snoop, invalidate, NACK, read-only, memory-log, and EOP fields; perf-counter value/config/result-control registers.
- L1TLB register-access state: write/read control, VMID exception interrupt control, write-data parity checking, read-return checking disable, and reserved bits.

The header does not encode whether a field is read-only, write-only, write-one-clear, or read/write. That access behavior must come from hardware documentation or from the MMHUB driver paths that consume these macros.

## Dependencies

Direct compile-time dependency is preprocessor-level: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this file and the matching `mmhub_1_7_offset.h`. The offset header contains corresponding `regDAGB3_*`, `regDAGB4_*`, and `regDAGB5_*` address macros plus base-index definitions. These shift/mask definitions are only meaningful when paired with those register offsets and the register access helpers in AMDGPU.

The chunk also depends on generated naming consistency across the whole ASIC register set. Consumers and table macros can synthesize or reference names by token, so `DAGB4_RDCLI0__VIRT_CHAN__SHIFT` must match the spelling of both the register token and the field token used elsewhere. No local include guards or helper macros are defined in this line range; this is a slice of a larger generated header.

Cross-version generated headers such as other `mmhub_*_sh_mask.h` files show the same DAGB schemas with different instance counts or ASIC-specific field layouts. That makes this file part of a family of hardware-generation contracts rather than standalone logic.

## Risks And Invariants

The main risk is bit-position correctness. A wrong shift or mask can silently program the wrong hardware field, affecting MMHUB arbitration, virtual-channel routing, clock gating, TLB behavior, credit accounting, or error handling. Because these constants are usually used in low-level MMIO writes, such mistakes can present as hangs, memory faults, performance regressions, missed diagnostics, or unreliable recovery.

Important invariants visible in this chunk:

- Most fields have exactly one `__SHIFT` and one `_MASK` definition with matching register and field names.
- Multi-client and multi-VC registers use repeated 4-bit lanes at shifts `0x0`, `0x4`, `0x8`, `0xc`, `0x10`, `0x14`, `0x18`, and `0x1c`.
- `RDCLI*` and `WRCLI*` client registers are structurally identical for clients 0-15 within `DAGB4`, and `DAGB5_RDCLI*` follows the same read-client schema.
- Pending/status registers commonly expose a full-width `0xFFFFFFFFL` mask, while FIFO and credit status registers use narrower masks.
- `DAGB4` has both read and write halves plus diagnostics; `DAGB5` is incomplete in this chunk and cannot be treated as a complete DAGB instance here.

Callers must still mask input values before shifting if helper code does not do so centrally. Register names containing `CLEAR`, `STATUS`, `OVERRIDE`, or `RESERVE` also require care: read-modify-write flows can accidentally acknowledge status, force debug behavior, or alter reserved bits if access semantics are not respected.

## Unresolved Cross-Chunk References

- Lines before 7080 contain the start of `DAGB3_FATAL_ERROR_STATUS3`, including the shifts and earlier masks for the same status register. This chunk only begins at the `MEMLOG` and `EOP` masks.
- Earlier chunks contain the rest of the `DAGB3` block, including its read/write client, DAGB control, fatal-error, and other register definitions not visible here.
- The next chunk continues `DAGB5_RD_ADDR_DAGB_LAZY_TIMER0`; line 9439 includes only `CLIENT0__SHIFT`, so the remaining shifts/masks for that register and the rest of `DAGB5` are unresolved here.
- Companion register address definitions live in `mmhub_1_7_offset.h`, not in this chunk. Without those offsets, these field constants do not identify actual MMIO addresses.
- Runtime semantics for enumerated fields such as virtual channel, urgency, bandwidth window, GMI level, jump mode, soft-stall override, fatal-error operation, and perf-counter selection are not defined in this header. They must be resolved from AMD MMHUB documentation or the `mmhub_v1_7.c` code paths that program/read these registers.
