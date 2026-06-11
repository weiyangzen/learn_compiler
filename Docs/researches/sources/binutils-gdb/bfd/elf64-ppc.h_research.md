# Research: sources/binutils-gdb/bfd/elf64-ppc.h

Source group: `group-000126-bac81ea02019`
Grouped report: `Docs/researches/groups/group-000126-bac81ea02019_research.md`

## `sources/binutils-gdb/bfd/elf64-ppc.h`
Purpose: PPC64 ELF backend interface shared between `ld` and BFD. This header is mostly a control/config surface for stub generation, TOC handling, TLS optimization, `.opd` editing, and multi-TOC partitioning.

Important symbols/configuration:
- `struct ppc64_elf_params` is the main contract. It carries linker-owned callbacks (`add_stub_section`, `layout_sections_again`, `edit`), the stub BFD, and many PPC64 policy flags.
- Notable knobs:
  - `group_size` controls stub section partitioning.
  - `tls_get_addr_opt`, `no_tls_get_addr_regsave` control special `__tls_get_addr` stub behavior.
  - `no_multi_toc`, `plt_static_chain`, `plt_thread_safe`, `plt_stub_align`, `plt_localentry0`, `power10_stubs`, `no_pcrel_opt` gate ABI/codegen details.
  - `non_overlapping_opd`, `emit_stub_syms`, `save_restore_funcs`, `object_in_toc` affect descriptor canonicalization, symbol emission, size optimizations, and TOC diagnostics.
- Exported entry points cover initialization and linker passes: stub BFD setup/building, `.opd`/`.toc` editing, TLS setup/optimization, TOC partition traversal, init/fini checks, and input-section iteration.

Dependencies/integration role:
- Uses core BFD/linker types (`bfd`, `asection`, `bfd_link_info`, `bfd_vma`).
- Intended as a backend-private API boundary: linker code populates `ppc64_elf_params`, then BFD backend code drives stub/TOC/TLS passes through these hooks.

Risks/study notes:
- Many fields are plain `int` feature toggles; backend behavior depends on correct initialization and consistent defaults.
- Callback-based control flow means call ordering matters, especially around section layout restarts and stub section creation.
- `.opd` and multi-TOC handling are ABI-sensitive; `non_overlapping_opd` and `no_multi_toc` likely affect link correctness, not just optimization.
