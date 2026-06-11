# Research: sources/bpf-next/arch/powerpc/kernel/module_64.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/module_64.c`
- Purpose: 64-bit PowerPC module relocation/stub handling for ELFv1/ELFv2 and PCREL/non-PCREL kernels, including `.stubs`, `.toc`/`.mygot`, and ftrace trampolines.
- Important symbols/config: `module_elf_check_arch()`, `get_stubs_size()`, `get_got_size()`, `module_frob_arch_sections()`, `create_stub()`, `stub_for_addr()`, `got_for_addr()`, `restore_r2()`, `apply_relocate_add()`. Key configs: `CONFIG_PPC64_ELF_ABI_V2`, `CONFIG_PPC_KERNEL_PCREL`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_PPC_FTRACE_OUT_OF_LINE`.
- Dependencies: PowerPC64 ABI rules (`func_desc_t`, local entry offsets), instruction patching/prefix encoding, ELF64 relocation types, module arch fields (`stubs_section`, `got_section`, `toc_section`, counters for stub/GOT/OOL state).
- Integration role: preprocesses module sections, computes exact stub/GOT capacity from relocation streams, materializes call stubs for external branches, fixes TOC semantics on non-PCREL kernels, and finalizes tracing trampolines.
- Risks: many config forks change semantics materially; REL24/REL34 range handling is subtle; `.TOC.` “dedotify” rewriting mutates symbol/version tables in-place; `restore_r2()` assumes a post-call nop unless livepatch already replaced it.
- Study notes: separate the model into three cases: ELFv1 descriptor-based, ELFv2 local-entry-based, and PCREL+GOT. The core load-time path is section frobbing, then relocation application, then optional ftrace stub setup.
