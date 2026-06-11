## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

Partial view of an AMD GPU NBIO 7.7.0 register shift/mask header. The visible content is entirely preprocessor constants mapping hardware register bitfields to `__SHIFT` and `_MASK` values. It is likely consumed by AMDGPU/NBIO code that builds register values through bit operations, but this chunk shows no functions or direct includes.

Important visible symbol groups:

- `TRAP4` through `TRAP15`: repeated trap configuration fields for enable, SMU interrupt, cross trigger, address low/high, command, and corresponding mask registers. Address-low fields start at bit 2 with `0xFFFFFFFC`, implying low address alignment bits are not represented.
- `SB_*`: PCI/secondary-bus bridge fields such as IO/memory/bus-master enable, secondary/subordinate bus numbers, IO/memory/prefetchable windows, IRQ bridge controls, root control, slot power limit, and ARI forwarding.
- `MCA_SMN_INT_*`: MCA/SMN interrupt request, MCM address, aperture ID, and cross-trigger control masks.
- `PARITY_*`: RAS parity controls, severity controls for uncorrected/corrected/UCP classes, status groups, counters, and threshold/reset fields.
- `RAS_GLOBAL_STATUS_LO/HI`: aggregate RAS event bits for parity severities, SMI/SCI/NMI sources, APML/sync-flood signals, and PCIe/NBIF port error bits.
- `MISC_RAS_CONTROL`, `MISC_SEVERITY_CONTROL`, `*_ACTION_CONTROL`: controls for interrupt/link-disable/sync-flood/APML behavior on RAS and PCIe port error events.

Dependencies are implicit rather than explicit: downstream code must combine these constants with register offsets from a companion address header and with AMDGPU register access helpers/macros. The `L` suffix makes constants C long integer literals; users should be mindful of type promotion when shifting or combining with 32-bit register values.

Integration role: this file is ABI/binary-tooling relevant because it encodes hardware-visible register layouts. Incorrect masks or shifts would cause writes to the wrong hardware bits, affecting PCI bridge setup, trap routing, RAS reporting, parity injection/status handling, and error escalation paths.

Risks and caveats:

- The chunk begins and ends mid-file; the first visible line is a dangling `0x8`, and the final macro is truncated at `PCIE0PortAParityErr_ACTION_C`, so this is not a complete compilable view.
- The repeated generated patterns reduce semantic clarity and make copy/paste generation mistakes hard to spot manually.
- Many status groups expose 32 one-bit `IdN` fields; consumers need correct group indexing because each group uses identical bit positions.
- Action-control masks can enable disruptive behavior such as link disable or sync flood; callers must avoid casual read-modify-write mistakes.

Study notes: treat this as a hardware schema, not algorithmic code. Read symbols by register block, then by field name. For any actual use, verify both the register offset definition and the corresponding shift/mask pair before changing code that writes these fields.
