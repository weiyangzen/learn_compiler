# Research: sources/binutils-gdb/bfd/elf32-arm.h

Source group: `group-000101-19ab66a2e2c7`
Grouped report: `Docs/researches/groups/group-000101-19ab66a2e2c7_research.md`

## `sources/binutils-gdb/bfd/elf32-arm.h`
- Purpose: public BFD-side interface for 32-bit ARM ELF linking support, especially linker-driven erratum workarounds, interworking, stub generation, and unwind/exidx post-processing.
- Important symbols/configuration: `bfd_arm_vfp11_fix` and `bfd_arm_stm32l4xx_fix` encode selectable workaround policies; `struct elf32_arm_params` centralizes linker knobs such as `thumb_entry_symbol`, `byteswap_code`, `target1_is_rel`, `target2_type`, `fix_v4bx`, `use_blx`, erratum flags, warning suppressions, PIC veneer control, exception-index merging, and CMSE import-library state.
- Linker entry points: `bfd_elf32_arm_set_target_params` applies `elf32_arm_params`; `bfd_elf32_arm_set_vfp11_fix`, `...set_cortex_a8_fix`, `...set_stm32l4xx_fix` configure erratum modes; `...erratum_scan` and `...fix_veneer_locations` imply a scan-then-patch workflow; `bfd_elf32_arm_allocate_interworking_sections`, `bfd_elf32_arm_process_before_allocation`, `elf32_arm_setup_section_lists`, `elf32_arm_size_stubs`, `elf32_arm_build_stubs`, and `elf32_arm_fix_exidx_coverage` are linker orchestration hooks.
- Dependencies: tightly coupled to BFD/ld internals through `bfd`, `bfd_link_info`, `bfd_section`, `bfd_signed_vma`, and callback-style stub-section creation hooks.
- Integration role: this header is the contract between the ARM ELF BFD backend and the linker backend; it exposes policy/configuration surfaces while hiding implementation in corresponding source files.
- Risks: many fields are plain `int`/`char *`, so correctness depends on convention rather than type safety; erratum handling and stub/exidx fixes are order-sensitive, and misuse of these hooks could silently produce wrong code layout rather than immediate failures.
- Study notes: read this as the ARM backend control surface. The most important conceptual clusters are: target parameterization, hardware-erratum mitigation, interworking/stub generation, and exception index repair.
