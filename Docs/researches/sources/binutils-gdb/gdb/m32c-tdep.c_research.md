# Research: sources/binutils-gdb/gdb/m32c-tdep.c

Source group: `group-000326-bf1b8710a73c`
Grouped report: `Docs/researches/groups/group-000326-bf1b8710a73c_research.md`

## `sources/binutils-gdb/gdb/m32c-tdep.c`

- Purpose: full target-dependent support for Renesas M32C/M16C in GDB: type model, raw/pseudo register architecture, prologue analysis, unwinding, inferior calls, return ABI, trampolines, and address/pointer conversion quirks.
- Important symbols:
  - `m32c_gdbarch_tdep` stores register tables, DWARF mappings, architecture-specific types, and ABI sizes.
  - Register-construction helpers/macros (`R`, `RBD`, `CB`, `CHL`, `CCAT`, etc.) plus read/write backends (`m32c_raw_*`, `m32c_banked_*`, `m32c_part_*`, `m32c_cat_*`, `m32c_r3r2r1r0_*`).
  - `make_types` and `make_regs` build the architecture-specific type/register model, including banked registers and DMA/system reggroups.
  - Prologue/unwind pipeline: `m32c_analyze_prologue`, `m32c_skip_prologue`, `m32c_frame_base`, `m32c_prev_register`, `m32c_unwind`.
  - Inferior-call ABI: `m32c_push_dummy_call`, `m32c_return_value`.
  - Trampoline/pointer handling: `m32c_skip_trampoline_code`, `m32c_m16c_address_to_pointer`, `m32c_m16c_pointer_to_address`.
- Dependencies: simulator register numbers from `sim/sim-m32c.h`, GDB frame/prologue/value/regcache/objectfile infrastructure, and architecture metadata from `gdbarch`.
- Integration role:
  - Creates `gdbarch` instances for both `bfd_mach_m16c` and `bfd_mach_m32c`.
  - Encodes notable hardware/ABI quirks: banked registers, mixed-width code/data addresses, m16c function trampolines, custom DWARF cooked-register mapping, and nonstandard save/restore grouping.
- Risks:
  - Register model is highly synthetic: many cooked registers depend on correct bank-selection and partial-register composition.
  - Prologue analyzer simulates instruction effects with partial opcode coverage; unfamiliar compiler sequences may unwind poorly.
  - M16C address/pointer conversion depends on `.plt` trampoline symbols; missing symbols degrade function-pointer fidelity and trigger warnings.
  - Return-value handling for larger scalars relies on a `mem0` symbol convention rather than pure register ABI.
- Study notes:
  - This file is organized around architecture subsystems: types/registers, prologue/unwind, calls/returns, trampoline/address fixes.
  - The pseudo-register machinery is the distinctive part; understanding `m32c_reg` and its read/write function pointers unlocks most of the rest.
