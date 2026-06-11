# Research: sources/binutils-gdb/gdb/mips-tdep.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gdb/mips-tdep.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gdb/mips-tdep.c/chunk-cbadd88d2c94-00001-of-00002_research.md` |
| 2 | 262144-292296 | `Docs/researches/chunks/sources/binutils-gdb/gdb/mips-tdep.c/chunk-cbadd88d2c94-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-cbadd88d2c94-00001-of-00002`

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

### Chunk 2: `chunk-cbadd88d2c94-00002-of-00002`

## `sources/binutils-gdb/gdb/mips-tdep.c`

Partial chunk from the middle/end of MIPS architecture initialization and module registration. The dominant purpose here is to construct or reuse a `gdbarch` for MIPS, validate target descriptions, apply ABI/ISA/FPU-specific settings, register unwind/disassembly behavior, and expose MIPS-specific `set/show` commands.

Important symbols and configuration:
- `mips_gdbarch_init` logic is the core of the chunk, although its signature starts earlier. This section finalizes `mips_regnum`, `num_regs`, `reg_names`, and optional DSP register numbering based on platform and target description data.
- Target-description validation is strict and string-driven: features `"org.gnu.gdb.mips.cpu"`, `"org.gnu.gdb.mips.cp0"`, `"org.gnu.gdb.mips.fpu"`, and optional `"org.gnu.gdb.mips.dsp"` must provide numbered registers matching expected names like `r0`-`r31`, `lo`, `hi`, `pc`, `badvaddr`, `status`, `cause`, `f0`-`f31`, `fcsr`, `fir`.
- `tdesc_property (..., PROPERTY_GP32/PROPERTY_GP64)` is used to infer raw register width. That feeds `tdep->register_size_valid_p` and `tdep->register_size`.
- Architecture reuse is keyed not just by `gdbarch_info`, but also by MIPS-specific fields in `mips_gdbarch_tdep`: `elf_flags`, `mips_abi`, `mips_isa`, `mips64_transfers_32bit_regs_p`, and FPU type. This chunk is deliberately “pedantic” about cache separation.
- ABI switch configures call/return conventions and scalar sizes:
  - `MIPS_ABI_O32`, `O64`, `EABI32`, `EABI64`, `N32`, `N64`
  - hooks like `mips_o32_push_dummy_call`, `mips_n32n64_return_value`, `mips_eabi_push_dummy_call`
  - width setters like `set_gdbarch_long_bit`, `set_gdbarch_ptr_bit`, `set_gdbarch_long_long_bit`, and for `N32/N64`, 128-bit long double with `floatformats_ibm_long_double`.
- Section-based override via `mips_find_long_bit_from_sections` can change `long` size and, for some ABIs, pointer size as well. The in-code table documents the intended ABI/`-mlongXX` interaction.
- Post-init hooks are important:
  - `gdbarch_init_osabi (info, gdbarch)` may mutate register layout.
  - `tdesc_use_registers (...)` installs target-description-backed register sets and then the code re-overrides register-name/reggroup handlers for pseudo-register handling.
  - register aliases are added with `user_reg_add` using ABI-specific alias tables.

Dependencies and integration role:
- Heavy dependency on GDB’s architecture framework: `gdbarch_alloc`, many `set_gdbarch_*` setters, `gdbarch_list_lookup_by_info`, `gdbarch_register`.
- Depends on target-description infrastructure: `tdesc_has_registers`, `tdesc_find_feature`, `tdesc_numbered_register`, `tdesc_use_registers`, `set_tdesc_property`.
- Uses BFD/ELF metadata for machine/ISA/ABI inference: `info.bfd_arch_info`, `bfd_mach_mips3900`, `EF_MIPS_*`.
- Integrates unwind and frame analysis by appending DWARF and MIPS-specific unwinders/sniffers.
- Integrates disassembly through `gdb_print_insn_mips`, implicit option presets per ABI, and `disassembler_options_mips ()`.
- `INIT_GDB_FILE (mips_tdep)` is the module entry point that registers the architecture backend and user-visible commands under `set/show mips`, `mipsfpu`, `heuristic-fence-post`, `mask-address`, and a compatibility toggle for 64-bit remote register transfer behavior.

Risks and edge cases visible in this chunk:
- Target-description validation is fail-fast: any missing required feature/register returns `NULL`, so slight XML/register-schema drift will prevent architecture creation.
- The FPU is treated as mandatory for target descriptions, with an explicit FIXME noting this is architecturally undesirable.
- ABI/pointer-size behavior is subtle; the code relies on both ABI defaults and section-based overrides, which is easy to misread and could produce hard-to-debug data-model mismatches.
- `pc_regnum`/`sp_regnum` are set relative to `num_regs`, then recomputed after OS ABI and target-description adjustments. That suggests pseudo-register layering is nontrivial and fragile if hooks change register counts unexpectedly.
- The comment around `EF_MIPS_32BITMODE` shows the file intentionally avoids a seemingly obvious ELF flag because toolchain behavior is inconsistent; that is a portability hazard area.
- Solib trampoline handling is explicitly overloaded for MIPS16 return trampolines, with comments acknowledging it as a poor fit.

Study notes:
- The chunk starts mid-branch, so the full rules for selecting initial register numbering and ABI/ISA/FPU values are earlier in the file.
- If studying behavior, trace `mips_register_name`, `mips_pseudo_register_*`, `mips_*_return_value`, `mips_find_long_bit_from_sections`, and the alias tables referenced here.
- The command layer is lightweight: `mips_abi_update` forces a `gdbarch` refresh, while `show_mips_abi`, `show_mips_compression`, and `mips_dump_tdep` are mainly inspection/debug surfaces over the architecture state built above.
