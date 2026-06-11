## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU DCN 4.2.0 register bitfield header. It provides `#define` constants for register field shifts and masks, not executable logic. The visible portion covers display output pipeline blocks: DPG, OPPBUF, OPP pipe control/CRC, FMT, OPP top/DSCRM, DC perfmon, ODM/OPTC input, and OTG timing/CRC/status/control fields.

Important symbol patterns:
- Every field is represented as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Repeated instance prefixes encode hardware pipes/instances: `DPG1`, `DPG2`, `DPG3`, `OPPBUF1..3`, `OPP_PIPE_CRC1..3`, `FMT2..3`, `ODM0..3`, `OTG0..1`.
- Masks are 32-bit register masks with `L` suffix, including full-width values like `0xFFFFFFFFL`.
- Common bitfield groups include enable/status/pending/clear/interrupt bits, timing dimensions, CRC windows/results, dithering controls, DSC forwarding, and dynamic refresh/vertical timing controls.

Dependencies are implicit: consumers need matching register address definitions from nearby ASIC register headers and AMD display driver macros that combine shifts/masks with MMIO reads/writes. This file itself has no includes or functions in the visible chunk.

Integration role: this header is ABI/binary-tooling relevant because it defines exact hardware register layouts used by kernel display code to program DCN hardware. Incorrect masks or shifts can cause bad MMIO programming, display timing errors, CRC/debug failures, missed interrupts, or clock/reset sequencing issues.

Risks:
- The chunk begins and ends mid-file, so include guards, license, and surrounding register groups are not visible.
- Definitions are highly repetitive; copy/generated errors would be hard to catch by review alone.
- Register fields such as `*_CLEAR`, `*_ACK`, `*_PENDING`, and clock/reset/status bits may have write-one-to-clear or hardware-latched semantics not documented here.
- `0xFFFFFFFFL` and high-bit masks rely on expected C integer widths/sign behavior in kernel macro usage.

Study notes:
- Treat this as a hardware contract table, not hand-authored business logic.
- Read by address block first: comments like `// addressBlock: dce_dc_optc_otg0_dispdec` group related registers.
- Compare instance families, e.g. `OTG0_*` vs `OTG1_*`, to identify per-pipe replicated hardware.
- Pair this file with the corresponding register-address header and driver code that uses these symbols to understand actual programming sequences.
