# Research: sources/binutils-gdb/gdb/riscv-tdep.c

Source group: `group-000349-e24019222531`
Grouped report: `Docs/researches/groups/group-000349-e24019222531_research.md`

## `sources/binutils-gdb/gdb/riscv-tdep.c`
Purpose: main RISC-V GDB target-dependent implementation. It builds the `gdbarch`, validates/normalizes target descriptions, defines register naming/types/groups, handles software breakpoints and single-step, implements prologue scanning/unwinding, inferior call ABI marshaling, and record/replay support.

Important symbols/configuration:
- Global knobs: `use_compressed_breakpoints`, `numeric_register_names`, `riscv_disassembler_options`, and debug booleans for breakpoints/infcall/unwinder/gdbarch.
- Feature-parsing classes: `riscv_register_feature` plus concrete `riscv_xreg_feature`, `riscv_freg_feature`, `riscv_virtual_feature`, `riscv_csr_feature`, `riscv_vector_feature`. These validate XML target-description features and populate `riscv_gdbarch_features`.
- `riscv_pending_register_alias` defers alias creation until `gdbarch` exists.
- `riscv_insn` is the local instruction decoder used for prologue analysis, software stepping, atomic-sequence handling, and record/replay classification.
- ABI/call machinery: `riscv_arg_info`, `riscv_call_info`, `riscv_struct_info`, `riscv_arg_location`, `riscv_push_dummy_call`, `riscv_return_value`.
- Unwinding: `riscv_unwind_cache`, `riscv_scan_prologue`, `riscv_frame_cache`, fallback `riscv_frame_unwind`.
- Record/replay: `riscv_recorded_insn`, `riscv_process_record`.

Dependencies:
- Heavy integration with GDB core abstractions: `gdbarch`, `regcache`, `target_desc`, DWARF unwinders, `trad_frame`, `prologue-value`, remote target memory/register access, CLI command registration, and record-full.
- Consumes opcode/ELF RISC-V metadata from `opcode/riscv*.h`, `elf/riscv.h`, and arch feature definitions from `arch/riscv.h`.
- OS/ABI hooks enter via `gdbarch_init_osabi`, `register_riscv_ravenscar_ops`, and optional syscall helpers stored in `riscv_gdbarch_tdep`.

Integration role:
- This is the central adapter between raw RISC-V target descriptions/runtime state and GDB’s generic architecture services.
- It prefers target descriptions when present, but repairs them when needed: preferred register names, pseudo `fflags`/`frm`, CSR aliasing, duplicate QEMU FPU/CSR register suppression, and feature inference from ELF when no tdesc exists.
- It also defines user-visible `set/show riscv ...` and `set/show debug riscv ...` command trees.

Risks:
- Large amount of opcode-specific logic is duplicated across decode, unwinding, software stepping, and record/replay; ISA extension drift can cause silent feature gaps.
- Prologue/epilogue scanning is heuristic and best-effort, especially with compressed instructions and arbitrary control flow.
- ABI marshaling is intricate; small mistakes in alignment, NaN-boxing, struct flattening, or by-reference placement could break inferior calls/returns.
- Unknown/duplicate target-description registers are handled defensively, but target quirks can still create visibility/access mismatches.
- Record/replay coverage is explicit and incomplete by design; unsupported instructions degrade functionality.

Study notes:
- Read `riscv_gdbarch_init` first: it shows how feature discovery, validation, pseudo-reg creation, and callback installation fit together.
- Then trace `riscv_insn::decode` into `riscv_scan_prologue`, `riscv_next_pc`, and `riscv_recorded_insn` to see how one decoder feeds multiple subsystems.
- The ABI path is split cleanly: location assignment (`riscv_arg_location`) vs actual register/stack writes (`riscv_push_dummy_call`) vs return extraction (`riscv_return_value`).
- `riscv_supply_regset` is a useful example of reconciling physical `fcsr` with logical/pseudo `fflags` and `frm`.
