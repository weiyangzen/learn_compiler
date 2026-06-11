# Research: sources/binutils-gdb/bfd/elf-ifunc.c

Source group: `group-000098-86be8b938d22`
Grouped report: `Docs/researches/groups/group-000098-86be8b938d22_research.md`

## `sources/binutils-gdb/bfd/elf-ifunc.c`

Purpose: common ELF support for `STT_GNU_IFUNC` during linking. It creates required sections and allocates PLT/GOT/relocation space for IFUNC definitions under PIC, PIE, dynamic executable, and static executable modes.

Important symbols/configuration:
- `_bfd_elf_create_ifunc_sections`: creates `.rel[a].ifunc` for PIC or `.iplt`, `.rel[a].iplt`, and `.igot[.plt]` for static executables, based on backend flags like `rela_plts_and_copies_p`, `plt_not_loaded`, `plt_readonly`, `want_got_plt`.
- `_bfd_elf_allocate_ifunc_dyn_relocs`: main sizing/policy routine. It decides whether IFUNC uses PLT, GOT, both, and where dynamic relocations are stored.
- Key policy variables: `use_plt`, `need_dynreloc`, `avoid_plt`, `h->pointer_equality_needed`, `h->ref_regular`, `h->plt.refcount`, `h->got.refcount`.

Dependencies/integration:
- Uses `elf_backend_data` sizing/alignment info and the global `elf_link_hash_table`.
- Mutates linker-owned sections (`splt`, `sgotplt`, `srelplt`, `srelgot`, `iplt`, `igotplt`, `irelplt`, `irelifunc`) and hash-entry offsets (`h->plt.offset`, `h->got.offset`).
- Integrates with later backend-specific `finish_dynamic_symbol` logic via offset/state decisions made here.

Risks:
- Pointer-equality semantics are a central correctness hazard. The code explicitly rejects some executable cases unless built as PIE or without PLT-based ambiguity.
- Allocation logic is branchy and mode-sensitive; section choice differs across PIC, dynamic executable, and static executable.
- It uses sentinel offsets like `(bfd_vma) -1` to mean “use GOTPLT / no GOT / no PLT”, so later code must interpret those consistently.
- The comment-based contract about `.got.plt` holding real function addresses versus `.got` holding PLT addresses is subtle and easy to misuse.

Study notes:
- Read this as policy, not relocation application: it only reserves space and encodes later decisions.
- The biggest conceptual split is “resolver call path” versus “symbol value materialization path”; IFUNC may need different storage for branches and address-taking.
- `head` relocation chains determine whether extra IFUNC resolver relocations are emitted and where they live.
