# Research: sources/binutils-gdb/bfd/elf32-ppc.h

Source group: `group-000114-545d6aca30bd`
Grouped report: `Docs/researches/groups/group-000114-545d6aca30bd_research.md`

## `sources/binutils-gdb/bfd/elf32-ppc.h`
Purpose: PowerPC ELF backend interface/header for linker-to-BFD coordination. Despite the comment saying “64-bit ELF”, the filename and contents are a shared PPC support header used by the `bfd` backend layer rather than a full implementation unit.

Important symbols/configuration:
- `enum ppc_elf_plt_type`: selects PLT layout strategy: `PLT_OLD`, `PLT_NEW`, `PLT_VXWORKS`, with `PLT_UNSET` as initialization/default state.
- `struct ppc_elf_params`: linker/backend policy bundle.
  - PLT knobs: `plt_style`, `plt_stub_align`, `emit_stub_syms`, `no_tls_get_addr_opt`.
  - codegen/relaxation/workaround knobs: `branch_trampolines`, `ppc476_workaround`, `pagesize_p2`, `pagesize`.
  - correctness/compat flags: `pic_fixup`, `vle_reloc_fixup`.
- Exported hooks:
  - parameter/setup: `ppc_elf_link_params`, `ppc_elf_select_plt_layout`
  - PLT/TLS decisions: `ppc_elf_inline_plt`, `ppc_elf_tls_setup`, `ppc_elf_tls_optimize`
  - symbol/segment cleanup: `ppc_elf_maybe_strip_sdata_syms`, `ppc_finish_symbols`, `ppc_elf_modify_segment_map`

Dependencies:
- BFD core types such as `bfd`, `asection`, `bfd_vma`, `bfd_link_info`.
- Hidden-visibility ABI via `ATTRIBUTE_HIDDEN`.

Integration role:
- Serves as the contract between linker policy code and PPC ELF backend implementation files.
- Centralizes backend tuning flags so higher-level linker logic can request PPC-specific layout/workaround behavior without exposing implementation details.

Risks:
- Many fields are plain `int` booleans; backend behavior depends on disciplined initialization by callers.
- The header exposes policy but not invariants; misuse of combinations like PLT mode plus TLS options could cause backend inconsistencies elsewhere.
- Comment/file-name mismatch suggests historical accretion; easy to misread scope.

Study notes:
- Read this together with the PPC ELF implementation that defines these hooks to see when each parameter is consumed.
- `pic_fixup` and `vle_reloc_fixup` are notable because they record backend-detected conditions, not just user options.
