# Research: sources/bpf-next/include/uapi/linux/posix_types.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/posix_types.h`
- Purpose/integration: baseline POSIX-visible kernel typedef glue, especially fd sets and a few common kernel scalar types.
- Key symbols/deps: includes `linux/stddef.h` and then arch-specific `asm/posix_types.h`; defines `__FD_SETSIZE` as 1024, `__kernel_fd_set`, `__kernel_sighandler_t`, `__kernel_key_t`, `__kernel_mqd_t`.
- Risks/study notes: actual type surface is completed by the arch header; fd-set size is frozen here for ABI compatibility, so any consumer relying on larger sets would be incompatible.
