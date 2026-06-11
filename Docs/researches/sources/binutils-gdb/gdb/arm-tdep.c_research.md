# Research: sources/binutils-gdb/gdb/arm-tdep.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gdb/arm-tdep.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gdb/arm-tdep.c/chunk-8718fc3519f0-00001-of-00002_research.md` |
| 2 | 262144-442578 | `Docs/researches/chunks/sources/binutils-gdb/gdb/arm-tdep.c/chunk-8718fc3519f0-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8718fc3519f0-00001-of-00002`

## `sources/binutils-gdb/gdb/arm-tdep.c` (partial)

Visible portion is the core ARM target-dependent layer for GDB. It ties together ARM/Thumb mode detection, prologue analysis, frame unwinding, `.ARM.exidx` parsing, Cortex-M exception unwinding, ABI-sensitive dummy-call setup, register typing/DWARF mappings, breakpoint adjustment for Thumb IT blocks, and large parts of ARM/Thumb displaced-stepping emulation.

Purpose and integration role:
- Acts as the main `gdbarch` support file for ARM, sitting between generic GDB frame/unwind/disassembly machinery and ARM-specific ABI/instruction semantics.
- Integrates heavily with frame APIs (`frame.h`, `frame-unwind.h`, `trad-frame.h`), target register/memory access (`regcache.h`, `target-*`), DWARF unwind support, BFD/ELF metadata, ARM architectural helpers (`arch/arm*.h`), and displaced stepping / software single-step support.
- Caches per-BFD metadata for ARM mapping symbols and exception tables using GDB registry keys (`arm_bfd_data_key`, `arm_exidx_data_key`).

Important symbols and configuration:
- Global toggles/config:
  - `arm_debug` with `arm_debug_printf`.
  - `arm_fp_model` / `current_fp_model`, `arm_abi_global` / `arm_abi_string`.
  - `arm_fallback_mode_string`, `arm_force_mode_string`.
  - `arm_apcs_32`, `arm_unwind_secure_frames`.
  - `arm_disassembler_options`, `valid_disassembly_styles`, `disassembly_style`.
- Per-file/per-obj structures:
  - `arm_mapping_symbol`, `arm_per_bfd`: cache `$a/$t/$d` mapping symbols for ARM vs Thumb vs data.
  - `arm_prologue_cache`: central unwind/prologue state, including multiple stack pointers for M-profile Security Extension and optional return-address signed state.
  - `arm_exidx_entry`, `arm_exidx_data`: parsed `.ARM.exidx` / `.ARM.extab` unwind cache.
  - `arm_dwarf2_prev_register_cache`: caches SP/MSP/PSP alias state for DWARF unwinding on Cortex-M.
- Register metadata:
  - `arm_register_aliases`, `arm_register_names`.
  - pseudo-register classifiers: `is_q_pseudo`, `is_s_pseudo`, `is_mve_pseudo`, `is_pacbti_pseudo`.
  - `arm_register_type`, `arm_dwarf_reg_to_regnum`, `arm_dwarf2_frame_init_reg`.

Key implementation areas in this chunk:
- Mode detection:
  - `arm_psr_thumb_bit`, `arm_is_thumb`, `arm_frame_is_thumb`, `arm_pc_is_thumb`.
  - Uses address LSB, mapping symbols, minimal-symbol special bit, user overrides, and live CPSR/xPSR fallback.
- Prologue parsing and classic unwinding:
  - `thumb_analyze_prologue` and `arm_analyze_prologue` symbolically track SP/frame-pointer evolution with `pv_t` / `pv_area`.
  - Recognizes many Thumb/ARM prologue idioms, stack protector setup, PACBTI signing/authentication state, and special helper calls that should be skipped.
  - `arm_make_prologue_cache`, `arm_prologue_prev_register`, `arm_prologue_unwind`.
- EHABI / `.ARM.exidx` unwinding:
  - `arm_exidx_new_objfile` parses `.ARM.exidx` and `.ARM.extab`, normalizes unwind bytecode, appends implicit `0xb0` finish, and caches per section.
  - `arm_exidx_fill_cache` interprets compact ARM unwind opcodes into `saved_regs`.
  - `arm_exidx_unwind_sniffer` prefers exidx only when it looks valid at the current PC/call site.
- Cortex-M special unwinding:
  - `arm_m_exception_cache` handles `EXC_RETURN`, `FNC_RETURN`, lockup magic PCs, secure/non-secure stack selection, FP lazy stacking, xPSR alignment bit, and alternate SP registers.
  - This is the most security-/profile-specific path in the visible chunk.
- Calling convention support:
  - `arm_push_dummy_call` implements ARM/AAPCS argument placement across core regs, stack, and VFP CPRCs.
  - `arm_vfp_call_candidate` and helpers classify aggregates for VFP register passing.
- Disassembly / breakpoint support:
  - `arm_adjust_breakpoint_address` moves Thumb breakpoints out of IT blocks by scanning mapping-symbol-bounded Thumb code.
- Displaced stepping:
  - Very large instruction-rewrite/emulation layer: `arm_process_displaced_insn`, `thumb_process_displaced_insn`, many `copy_*`, `cleanup_*`, `decode_*` helpers.
  - Rewrites PC-relative, branching, load/store, block-transfer, SVC, preload, and coprocessor instructions into scratch-space-safe forms, then repairs architectural effects in cleanup.

Dependencies and interactions:
- BFD/ELF:
  - Uses section lookup, contents reads, endianness helpers, ELF ARM unwind sections/constants.
- DWARF:
  - Overrides PC/PSR/SP handling where ARM needs T-bit reconstruction or SP-alias repair.
- Frame system:
  - Multiple unwinders coexist: prologue-based, exidx-based, epilogue-based, stub, and M-profile exception unwinder.
- ARM-specific helpers/macros:
  - Relies on instruction classifiers like `thumb_insn_size`, `thumb_instruction_changes_pc`, `BranchDest`, PAC/BTI macros, and ARM register constants from ARM headers.
- Target descriptions:
  - Uses XML/target-desc register typing when present, but overrides NEON/VFP presentation.

Risks and maintenance hotspots:
- The file is heavily heuristic. Prologue skipping/unwinding depends on hand-decoded instruction patterns and may drift with new compiler output.
- ARM/Thumb PC semantics are subtle and repeated throughout: pipeline bias, Thumb bit stripping/preservation, `BX` state switch, EXC_RETURN magic values.
- Cortex-M Security Extension handling is fragile by nature: alias resolution for `MSP/PSP`, secure/non-secure transitions, and lazy FP stacking all depend on exact architectural state.
- `.ARM.exidx` support intentionally falls back when encountering reserved/spare/refuse-to-unwind cases; behavior may differ across toolchains/linkers.
- Big-endian NEON note is explicitly marked FIXME: vector field ordering in `arm_neon_double_type` / `arm_neon_quad_type` is not fully correct.
- Displaced stepping is broad but partial by construction; many paths use warnings, unpredictable handling, or simplified emulation for rare cases.

Study notes:
- Best reading order in this chunk:
  1. Mode/address helpers: `arm_pc_is_thumb`, `arm_addr_bits_remove`.
  2. `arm_prologue_cache` plus `thumb_analyze_prologue` / `arm_analyze_prologue`.
  3. `arm_exidx_*` and `arm_m_exception_*` unwinders.
  4. `arm_push_dummy_call` and VFP CPRC helpers.
  5. Register typing/DWARF mapping.
  6. Displaced stepping decode/copy/cleanup pipeline.
- The file mixes three distinct knowledge domains: ARM ISA decoding, ABI/calling convention rules, and GDB frame/unwind architecture. Keeping those mental buckets separate helps.
- This is only the first chunk; visible code already defines most core ARM unwind/step mechanics, but later file content may add architecture registration, command initialization, or remaining disassembly hooks.

### Chunk 2: `chunk-8718fc3519f0-00002-of-00002`

## `sources/binutils-gdb/gdb/arm-tdep.c`

Partial view of GDB’s ARM target-dependent layer. This chunk covers four main areas: instruction printing/breakpoint selection, ABI-aware return value handling, architecture/target-description initialization, and process-record decoding for ARM/Thumb/Thumb-2 instructions.

- Purpose: binds ARM-specific behavior into `gdbarch`, including software breakpoint bytes, Thumb/Thumb-2 mode handling, return-value ABI rules, trampoline skipping, register naming/pseudos, remote register packet guessing, target-description validation, and reversible execution (`process record`) decoding.
- Important symbols:
  - Breakpoint path: `arm_breakpoint_kind_from_pc`, `arm_sw_breakpoint_from_kind`, `arm_breakpoint_kind_from_current_state`, plus default breakpoint byte arrays for ARM/Thumb endian variants.
  - ABI/returns: `arm_extract_return_value`, `arm_store_return_value`, `arm_return_in_memory`, `arm_return_value`.
  - Trampolines/stubs: `arm_skip_cmse_entry`, `arm_is_sgstubs_section`, `arm_skip_stub`.
  - Architecture updates and CLI knobs: `arm_update_current_architecture`, `set_fp_model_sfunc`, `arm_set_abi`, `set_disassembly_style_sfunc`, corresponding `show_*` helpers, and `INIT_GDB_FILE (arm_tdep)` command registration.
  - Register model: `arm_register_name`, `arm_write_pc`, `arm_neon_quad_read/write`, `arm_pseudo_read_value`, `arm_pseudo_write`, `arm_register_reggroup_p`.
  - Architecture construction: `arm_gdbarch_init`, `arm_dump_tdep`, `arm_register_g_packet_guesses`, `arm_gnu_triplet_regexp`, `arm_get_pc_address_flags`.
  - Process record core: `arm_insn_decode_record`, `decode_insn`, `arm_process_record`, dozens of `arm_record_*`, `thumb_record_*`, and `thumb2_record_*` helpers.
  - Selftests: `arm_record_test`, `arm_analyze_prologue_test`.
- Configuration and feature detection:
  - ABI selection is driven by global `arm_abi_global` / `arm_fp_model`, ELF `EI_OSABI`, `e_flags`, and ARM build attributes like `Tag_ABI_VFP_args`, `Tag_CPU_arch[_profile]`, PAC/BTI attributes.
  - Target descriptions are validated against feature names such as `org.gnu.gdb.arm.core`, `org.gnu.gdb.arm.m-profile`, `org.gnu.gdb.arm.vfp`, `org.gnu.gdb.arm.neon`, `org.gnu.gdb.arm.m-profile-mve`, `org.gnu.gdb.arm.m-profile-pacbti`, `org.gnu.gdb.arm.secext`, and TLS/m-system features.
  - Pseudo-register exposure is conditional on available VFP/NEON/MVE/PACBTI state; command surface includes `set/show arm fpu`, `abi`, `fallback-mode`, `force-mode`, `unwind-secure-frames`, and disassembler register naming style.
- Dependencies visible in this chunk:
  - Core GDB architecture APIs: `gdbarch_*`, `frame_unwind_*`, `dwarf2_*`, `value::*`, `regcache`, `target_read_memory`, `record_full_arch_list_add_*`, `find_pc_partial_function`, `lookup_minimal_symbol`, `find_pc_section`.
  - BFD/ELF plumbing: `bfd_target_*`, `elf_elfheader`, `bfd_elf_get_obj_attr_int`, section/symbol metadata, target descriptions.
  - ARM-specific helpers defined elsewhere in the file or repo: `arm_pc_is_thumb`, `thumb_insn_size`, `arm_vfp_abi_for_function`, `arm_vfp_call_candidate`, `arm_adjust_breakpoint_address`, `arm_print_float_info`, `arm_dwarf_reg_to_regnum`, `arm_prologue_unwind`, `arm_exidx_unwind`, `arm_skip_bx_reg`, `arm_create_target_description`, `arm_create_mprofile_target_description`.
- Integration role:
  - `arm_gdbarch_init` is the central integration point: it synthesizes detected ABI/features into `arm_gdbarch_tdep`, selects breakpoint encodings, installs register/return/disassembly/unwinding hooks, and wires pseudo registers and OSABI overrides.
  - `INIT_GDB_FILE (arm_tdep)` registers the architecture backend, ELF OSABI sniffer, new-objfile observer, user commands, and selftests.
  - `arm_process_record` plugs ARM/Thumb instruction decoding into GDB reverse execution by recording the registers/memory each instruction may modify.
- Risks and sharp edges:
  - Many process-record paths still return unsupported/failure for SPSR-sensitive, coprocessor, banked-register, or less-common instructions; reverse execution coverage is incomplete by design in this chunk.
  - Process-record decoding is heavily hand-written bitfield logic; correctness depends on many magic masks/opcode tables and can drift with ISA extensions.
  - `have_neon` is initialized but not set in the visible chunk, while pseudo-Q register count depends on `have_neon` vs `have_mve`; this likely relies on omitted code or may be fragile if not updated elsewhere.
  - `arm_breakpoint_kind_from_pc` reads target memory to distinguish Thumb vs Thumb-2 replacement size; unreadable memory falls back to smaller/default logic.
  - ABI inference prefers heuristics when ELF metadata is incomplete; comments explicitly note toolchain inconsistencies.
  - Stub skipping is symbol-name driven for several cases (`_call_via_*`, `__foo_from_arm`, `__acle_se_*`), so stripped/minimal-symbol-poor binaries may degrade behavior.
- Study notes:
  - Read `arm_gdbarch_init` first; it explains most feature flags and how the backend is assembled.
  - Then trace return-value behavior through `arm_return_value` and its helpers to understand APCS vs AAPCS and VFP ABI divergence.
  - For reverse execution, start at `arm_process_record` → `decode_insn` → per-encoding handlers; the static dispatch tables give the high-level decode map.
  - The selftests at the end are useful landmarks for expected decode behavior and for understanding the abstract instruction-reader testing pattern.
