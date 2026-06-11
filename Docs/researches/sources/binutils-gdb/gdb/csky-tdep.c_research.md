# Research: sources/binutils-gdb/gdb/csky-tdep.c

Source group: `group-000294-fb11f7054b9a`
Grouped report: `Docs/researches/groups/group-000294-fb11f7054b9a_research.md`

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
