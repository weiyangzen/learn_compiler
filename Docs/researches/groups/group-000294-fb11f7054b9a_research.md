## `sources/binutils-gdb/gdb/cris-tdep.c`
Purpose: CRIS target backend for GDB. It builds the `gdbarch` for CRISv10/CRISv32, defines register numbering/naming/types, unwinding, ABI call/return handling, software breakpoints, core-file regset decoding, signal trampoline handling, prologue scanning, and CRISv10 software single-step emulation.

Important symbols/configuration:
- `enum cris_regnums`, `enum cris_num_regs`: canonical register layout, including CRISv32 pseudo-PC/support regs.
- User-tunable globals: `usr_cmd_cris_version`, `usr_cmd_cris_mode`, `usr_cmd_cris_dwarf2_cfi`; exposed via `set cris-version`, `set cris-mode`, `set cris-dwarf2-cfi`.
- `cris_gdbarch_init`: central architecture factory; branches hard on CRIS version and mode to install version-specific hooks.
- Unwinding: `cris_unwind_cache`, `cris_frame_unwind_cache`, `cris_sigtramp_frame_unwind_cache`, `cris_scan_prologue`, `crisv32_scan_prologue`.
- ABI calls: `cris_push_dummy_call`, `cris_return_value`, `cris_extract_return_value`, `cris_store_return_value`.
- Single-step machinery for CRISv10: `inst_env_type`, `find_step_target`, many opcode simulators dispatched by `cris_gdb_func`.
- Core-file regset support: `cris_supply_gregset`, `cris_iterate_over_regset_sections`.

Dependencies/integration:
- Heavy GDB frame/gdbarch APIs: `frame-unwind`, `trad-frame`, `dwarf2/frame`, `regcache`, `regset`, `osabi`.
- CRIS ISA metadata from `opcode/cris.h` and special-register descriptions via external `cris_spec_regs[]`.
- Linux signal trampoline decoding depends on exact kernel `sigcontext`/`ucontext` layouts hardcoded in `cris_sigcontext_addr`.
- Registers OSABI hooks via `gdbarch_init_osabi`; installs custom unwinders before/after DWARF depending on settings.

Risks:
- Prologue scanning is explicitly brittle and GCC-pattern-specific; comments note it breaks on minor compiler changes.
- Multiple FIXME comments around delay slots and saved PC reconstruction, especially CRISv32 signal frames.
- Signal-frame offsets are magic constants tied to Linux kernel structs.
- Single-step emulation is extensive handwritten instruction semantics; easy to desync from ISA evolution.
- Version/mode selection can be forced by user commands, so bad settings can mis-shape the whole arch model.

Study notes:
- Read `cris_gdbarch_init` first to see the overall feature matrix.
- Then trace unwind flow: normal frame (`cris_scan_prologue`) vs signal trampoline (`cris_sigtramp_*`).
- For execution semantics, focus on `find_step_target` plus opcode helpers rather than every tiny helper in isolation.

## `sources/binutils-gdb/gdb/cris-tdep.h`
Purpose: tiny CRIS target-dependent `gdbarch` state carrier.

Important symbols/configuration:
- `struct cris_gdbarch_tdep`: stores `cris_version`, `cris_mode`, and `cris_dwarf2_cfi`.

Dependencies/integration:
- Included by `cris-tdep.c`; instances are allocated in `cris_gdbarch_init` and read everywhere via `gdbarch_tdep<cris_gdbarch_tdep>`.

Risks:
- Minimal state means most behavior is driven indirectly by globals/user settings at arch construction time, not by richer runtime validation.

Study notes:
- This header is the contract for per-architecture CRIS state; all interesting behavior lives in the `.c` file.

## `sources/binutils-gdb/gdb/csky-linux-tdep.c`
Purpose: GNU/Linux CSKY OSABI layer. Adds Linux-specific regset/core-file decoding, shared-library/TLS hooks, and signal trampoline unwinders on top of the generic CSKY architecture backend.

Important symbols/configuration:
- Core-note sizing/macros: `SIZEOF_CSKY_GREGSET`, `SIZEOF_CSKY_FREGSET`, `SIZEOF_CSKY_FREGSET_K4X`.
- Register mapping tables: `csky_gregset_offset[]`, `csky_fregset_offset[]`.
- Regset handlers: `csky_supply_gregset`, `csky_collect_gregset`, `csky_supply_fregset`, `csky_collect_fregset`.
- Signal unwinders: `csky_linux_rt_sigreturn_tramp_frame`, `csky_linux_rt_sigreturn_tramp_frame_kernel_4x` with init helpers for pre-4.x and 4.x kernel layouts.
- `csky_linux_init_abi`: OSABI entry point registering Linux behavior.

Dependencies/integration:
- Depends on generic CSKY register numbering/macros from `csky-tdep.h`.
- Integrates with `linux_init_abi`, `glibc_skip_solib_resolver`, `solib-svr4-linux`, `svr4_fetch_objfile_link_map`, and tramp-frame APIs.
- Installed through `gdbarch_register_osabi (..., GDB_OSABI_LINUX, csky_linux_init_abi)`.

Risks:
- `.reg2` parsing bifurcates on section size; kernel-version-dependent layouts are hardcoded.
- `collect`/`supply` logic uses manual offsets and register-name existence checks; wrong tdesc/register layout can silently mis-map data.
- Signal-frame offsets are ABI/kernel-structure constants, so kernel drift would break unwinding.

Study notes:
- Start with `csky_linux_init_abi`, then inspect regset handlers and the two sigreturn tramp-frame initializers.
- The 400-byte `.reg2` case is the main nontrivial compatibility path.

## `sources/binutils-gdb/gdb/csky-tdep.c`
Purpose: main CSKY architecture backend for GDB. It defines register inventory/types/groups, target-description validation, dummy-call ABI, return-value ABI, prologue analysis and frame unwinding, breakpoint sizing, pseudo-register handling for float/vector subregisters, and architecture initialization.

Important symbols/configuration:
- Debug knob: `csky_debug`.
- Target-description support tables: `csky_supported_tdesc_feature_names`, `csky_supported_*_regs`, plus helpers `csky_get_supported_tdesc_registers_count` / `..._by_index`.
- Register plumbing: `csky_register_name`, `csky_register_type`, `csky_read_pc`, `csky_write_pc`, reggroups.
- ABI: `csky_push_dummy_call`, `csky_return_value`, `csky_frame_align`.
- Unwinding/prologue logic: `csky_analyze_prologue`, `csky_frame_unwind_cache`, `csky_stack_frame_destroyed_p`, `csky_skip_prologue`, `csky_analyze_lr_type`.
- Stub unwinder for PLT/branch veneers: `csky_stub_unwind`.
- Pseudo registers: `csky_pseudo_register_name`, `csky_pseudo_register_read`, `csky_pseudo_register_write`.
- `csky_gdbarch_init`: orchestrates ELF attribute parsing, tdesc validation, hook installation, pseudo-reg creation.

Dependencies/integration:
- Uses ELF attributes (`Tag_CSKY_FPU_ABI`, `Tag_CSKY_VDSP_VERSION`, `Tag_CSKY_FPU_HARDFP`) via `elf/csky.h` / `elf-bfd.h`.
- Instruction decoding relies almost entirely on macros from `csky-tdep.h`.
- Hooks into DWARF unwinding, OSABI-specific overrides, overlay manager, target descriptions, remote stubs, and reggroups.
- Pseudo-reg behavior depends on whether XML tdesc exposed `vr*`/`fr*` banks.

Risks:
- Prologue analysis is heuristic and opcode-pattern-driven; complex or compiler-novel prologues can unwind incorrectly.
- Some code quality issues are visible even in this subset: duplicate `"r28"` entry in `csky_supported_gpr_regs`, typoed comments, and mixed offset logic in regset/prologue code worth reviewing.
- Target-description validation is strict for essential regs but permissive elsewhere; partial tdesscriptions may produce awkward hybrid architectures.
- Pseudo-register slicing depends on vector/float layout assumptions and can return unavailable lanes for some indices.

Study notes:
- Read `csky_gdbarch_init` first to understand how ELF attrs and XML tdesc shape the final architecture.
- Next inspect `csky_analyze_prologue`; it is the key unwinding heuristic and explains most of the instruction macros in the header.
- Stub unwinding and pseudo-register mapping are the two secondary subsystems most likely to matter in debugging failures.

## `sources/binutils-gdb/gdb/csky-tdep.h`
Purpose: CSKY target header exporting per-arch state, register numbers, signal-frame constants, and a large set of instruction-decoding macros used by the backend.

Important symbols/configuration:
- `struct csky_gdbarch_tdep`: stores FPU ABI, hard-float flag, VDSP version, and pseudo-register capabilities.
- `enum csky_regnum`: canonical register numbers, including sparse/high-numbered special regs like `CSKY_FR16_REGNUM = 1172`.
- `enum lr_type_t`, `enum csky_insn_size_t`.
- Tdesc validation constants: `CSKY_TDESC_REGS_*`, `CSKY_FULL16_ONEHOT_VALUE`.
- ISA decode macros for stores/loads/push/pop/frame setup/branches/control-register access, used heavily by `csky_analyze_prologue`.
- Linux signal/trampoline constants such as `CSKY_SIGINFO_OFFSET`, `CSKY_MOVI_R7_173`, `CSKY_MOVI_R7_139`.

Dependencies/integration:
- Shared by both `csky-tdep.c` and `csky-linux-tdep.c`.
- Encodes ABI, instruction, and kernel-layout knowledge inline as macros rather than tables or helper functions.

Risks:
- Very macro-dense; correctness depends on bitmask definitions matching the ISA exactly.
- Sparse register numbering plus `CSKY_MAX_REGS`/`CSKY_NUM_REGS` shortcuts create room for off-by-one or tdesc mismatches.
- Signal and long-branch constants are raw magic values with little abstraction.

Study notes:
- Treat this as the decode vocabulary for the `.c` files.
- The prologue-analysis macros around `SUBI`, `PUSH`, `MOV_FP_SP`, and `R4` adjusters are the most important subset.

## `sources/binutils-gdb/gdb/ctfread.c`
Purpose: CTF debug-info reader for GDB. When `ENABLE_LIBCTF` is on, it opens `.ctf` archives/dictionaries, converts CTF type graphs into GDB `struct type` objects, builds symbols for types/variables/functions, and emits compunit symtabs.

Important symbols/configuration:
- Debug knob/macros: `debug_ctf`, `ctf_debug_printf`, `CTF_SCOPED_DEBUG_START_END`.
- Ownership wrappers: `ctf_archive_up`, `ctf_dict_up`, `ctf_per_objfile`.
- Per-build context: `ctf_context` with `type_map` cache from `ctf_id_t` to GDB type.
- Type readers: `read_base_type`, `read_structure_type`, `read_enum_type`, `read_array_type`, `read_pointer_type`, `read_typedef_type`, `read_forward_type`, `read_func_kind_type`, `read_type_record`.
- Member/symbol callbacks: `ctf_add_member_cb`, `ctf_add_enum_member_cb`, `ctf_add_type_cb`, `ctf_add_var_cb`.
- Archive build flow: `build_ctf_archive_member`, `elfctf_build_symtabs`.

Dependencies/integration:
- Optional on `ENABLE_LIBCTF`; otherwise `elfctf_build_symtabs` is a no-op.
- Uses libctf APIs (`ctf_bfdopen`, `ctf_dict_open`, `ctf_type_iter`, `ctf_variable_iter`, `ctf_archive_iter`).
- Integrates with GDB symbol-building infrastructure: `buildsym_compunit`, `objfile`, `symbol`, `expanded_symbols_functions`, minimal symbols for addresses.
- Imports parent dictionaries for archive members other than `.ctf`, enabling uniquified/shared type graphs.

Risks:
- Type construction is partially lazy and partially recursive; cycles rely on early `set_tid_type` placement to avoid infinite recursion.
- A number of failures only emit `complaint` and continue with `builtin_error`, so malformed/incomplete CTF can degrade silently.
- Array CV-qualification handling (`add_array_cv_type`) mutates copied nested array types and is subtle.
- Address binding for functions/variables relies on minimal-symbol lookup by name; ambiguous or missing minsymbols limit fidelity.

Study notes:
- The main control flow is `elfctf_build_symtabs` -> `ctf_archive_iter` -> `build_ctf_archive_member`.
- For type semantics, `read_type_record` is the dispatch hub and `type_map` is the key recursion guard/cache.
- Compare struct/enum handling with DWARF readers if you need to understand symbol/table-building conventions.

## `sources/binutils-gdb/gdb/ctfread.h`
Purpose: public declaration for the CTF symtab builder.

Important symbols/configuration:
- `elfctf_build_symtabs (struct objfile *objfile)`.

Dependencies/integration:
- Called from ELF-reading code to trigger CTF ingestion for an objfile; implementation is conditional in `ctfread.c`.

Risks:
- None in the header itself; behavior depends entirely on whether GDB was built with libctf support.

Study notes:
- This is just the linkage point between ELF/object-file readers and the CTF backend.
