# Research: sources/binutils-gdb/bfd/elf32-am33lin.c

Source group: `group-000100-51a8f22d89f3`
Grouped report: `Docs/researches/groups/group-000100-51a8f22d89f3_research.md`

## `sources/binutils-gdb/bfd/elf32-am33lin.c`
Purpose: thin BFD ELF backend wrapper for 32-bit GNU/Linux on Matsushita AM33/MN10300. It mainly sets target identity macros, renames shared mn10300 backend entry points to AM33-specific names, and adds Linux core-dump NOTE parsing before including the common implementation from `elf-m10300.c`.

Important symbols/configuration:
- Target macros define the backend contract: `TARGET_LITTLE_NAME`, `ELF_ARCH`, `ELF_TARGET_ID`, `ELF_MACHINE_CODE`, `ELF_MACHINE_ALT1`, `ELF_MAXPAGESIZE`.
- Function renames map generic mn10300 hooks onto AM33 symbols: `_bfd_mn10300_elf_merge_private_bfd_data`, `_bfd_mn10300_elf_object_p`, `_bfd_mn10300_elf_final_write_processing`.
- `elf32_am33lin_grok_prstatus` handles Linux/am33 `prstatus` notes of size `184` or `188`, extracting signal, pid, and register block metadata, then synthesizing a `.reg` pseudosection.
- `elf32_am33lin_grok_psinfo` handles Linux/am33 `prpsinfo` note size `124`, extracting `program` and `command`, then trimming a trailing space from args.
- Backend hooks are installed via `elf_backend_grok_prstatus`, `elf_backend_grok_psinfo`, and `elf_backend_linux_prpsinfo32_ugid16`.

Dependencies:
- Core BFD/ELF infrastructure from `bfd.h`, `elf-bfd.h`, and `elf/mn10300.h`.
- Uses `elf_tdata(abfd)->core`, `bfd_get_16`, `bfd_get_32`, `_bfd_elfcore_make_pseudosection`, and `_bfd_elfcore_strndup`.
- The real relocation/link/object behavior is delegated to included shared code in `elf-m10300.c`.

Integration role:
- This file is effectively the Linux-AM33 specialization layer for the generic mn10300 ELF backend.
- Its ABI-sensitive job is core-file interoperability: translating Linux NOTE payload layouts into BFD core metadata and pseudo-register sections expected by debuggers.

Risks:
- NOTE parsing relies on hard-coded structure sizes and field offsets (`12`, `24`, `72`, etc.); kernel layout drift would silently break core parsing.
- No fallback parsing beyond known note sizes, so variant kernels/toolchains may yield rejected core notes.
- Command trimming assumes a mutable NUL-terminated buffer from `_bfd_elfcore_strndup`.

Study notes:
- Read this together with `elf-m10300.c`; nearly all non-core-dump behavior lives there.
- The main thing to retain is that this file is mostly backend registration plus ABI-specific NOTE decoding.
