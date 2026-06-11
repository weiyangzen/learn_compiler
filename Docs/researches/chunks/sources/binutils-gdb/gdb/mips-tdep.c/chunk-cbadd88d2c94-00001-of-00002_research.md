## `sources/binutils-gdb/gdb/mips-tdep.c`

Partial view of GDB’s MIPS target backend. This chunk is the core architecture/ABI layer that teaches GDB how to interpret MIPS registers, instruction sets, stack frames, breakpoints, return conventions, trampoline code, and inferior function calls across standard MIPS, MIPS16, and microMIPS.

- **Purpose**
  - Implements MIPS-specific `gdbarch` behavior: register naming/types, ABI sizing, PC/address handling, unwinding, prologue skipping, software single-step, breakpoint encoding, floating-point display, and call/return ABI marshalling.
  - Handles three instruction encodings in one file: standard MIPS32/64, MIPS16, and microMIPS, including compressed-ISA address tagging via bit 0.

- **Important symbols / configuration**
  - Global knobs: `mips_abi_string`, `mips_fpu_type_auto`, `mips_fpu_type`, `mips64_transfers_32bit_regs_p`, `mask_address_var`, `mips_compression_string`, `heuristic_fence_post`, `mips_debug`.
  - ABI/ISA queries: `mips_abi`, `mips_isa_regsize`, `mips_abi_regsize`, `mips_eabi`, `mips_get_fpu_type`, `mips_pc_isa`.
  - Compressed ISA helpers: `is_compact_addr`, `make_compact_addr`, `unmake_compact_addr`, `mips_pc_is_mips16`, `mips_pc_is_micromips`, `mips_adjust_dwarf2_addr`, `mips_adjust_dwarf2_line`.
  - Register model: `mips_register_name`, `mips_register_type`, `mips_pseudo_register_type`, `mips_pseudo_register_read/write`, `mips_register_reggroup_p`.
  - Single-step / control flow: `mips_fetch_instruction`, `mips32_next_pc`, `micromips_next_pc`, `mips16_next_pc`, `mips_software_single_step`, `*_instruction_has_delay_slot`.
  - Prologue/unwind: `mips16_scan_prologue`, `micromips_scan_prologue`, `mips32_scan_prologue` plus matching `*_frame_cache`, `*_frame_unwind`, `*_frame_base`.
  - Call ABI marshalling: `mips_eabi_push_dummy_call`, `mips_n32n64_push_dummy_call`, `mips_o32_push_dummy_call`, `mips_o64_push_dummy_call` and paired `*_return_value`.
  - Trampoline/stub handling: `mips_skip_mips16_trampoline_code`, `mips_skip_pic_trampoline_code`, `mips_skip_trampoline_code`, `mips_in_return_stub`.

- **Dependencies**
  - Heavy dependence on GDB internals: `gdbarch`, `regcache`, frame/unwind APIs, target memory access, symbol/minsym lookup, type/value formatting, DWARF line/frame support, remote protocol support, target descriptions.
  - ELF/BFD/opcodes integration is central: `elf/mips.h` flags, `st_other` compressed-ISA annotations, `bfd_arch_info`, MIPS opcode field decoding, disassembler hooks.
  - `mips_gdbarch_tdep` is the main per-arch state carrier; several paths also rely on function pointers inside tdep such as `syscall_next_pc`.

- **Integration role**
  - This file is effectively the MIPS “policy engine” for GDB: other subsystems ask it how to decode registers, whether a PC is in compressed code, how to unwind a frame, where to place a software breakpoint, how to step through delay slots or LL/SC sequences, and how to synthesize inferior calls.
  - The visible start of `mips_gdbarch_init` shows architecture construction driven by ELF flags, `.mdebug.*` sections, GNU MIPS ABI FP attributes, target descriptions, OSABI, and previous-arch fallback.

- **Risks / sharp edges**
  - Many behaviors are heuristic and opcode-pattern based: prologue scanning, trampoline detection, atomic sequence stepping, and function-start recovery can fail on unusual compiler output.
  - Global mutable config is used during arch selection instead of purely per-arch state; comments mark this as a known design issue.
  - Raw vs cooked register numbering is nontrivial: pseudo registers live in `[num_regs, 2*num_regs)`, and multiple helpers assume callers respect that layout.
  - Compressed ISA correctness depends on both low-bit PC tagging and minimal-symbol special flags; inconsistency between DWARF, ELF symbols, and runtime PC would break unwinding/breakpoints.
  - Endianness/sign-extension rules are scattered across ABI-specific argument and return paths; these are high-risk for regressions.
  - `mips_adjust_dwarf2_line` keeps static state (`pc`, `adj_pc`), which is stateful and easy to misuse.
  - `mips2_fp_compat` has FR-bit logic explicitly disabled, so 64-bit FPR compatibility mode handling is intentionally incomplete.
  - `mips_print_float_info` mixes `file` output with direct `stdout` writes for `"mask"` and `"flags"`, which looks inconsistent.

- **Study notes**
  - Follow the control-flow path `mips_pc_isa` -> `mips_fetch_instruction` -> `*_next_pc` / `*_instruction_has_delay_slot` to understand stepping and breakpoint adjustment.
  - The unwinder logic is split by ISA but structurally parallel; comparing `mips16_scan_prologue`, `micromips_scan_prologue`, and `mips32_scan_prologue` is the fastest way to learn supported prologue patterns.
  - ABI call handling is duplicated per ABI family; compare `*_push_dummy_call` and `*_return_value` side by side to see the exact argument/return rules GDB models.
  - Symbol handling around `mips_elf_make_msymbol_special` and `mips_make_symbol_special` is critical: it repairs compressed-ISA address semantics that ELF metadata split across address bits and `st_other`.
  - This chunk ends mid-`mips_gdbarch_init`; register numbering/layout setup for Linux is visible, but the rest of architecture finalization is outside the provided view.
