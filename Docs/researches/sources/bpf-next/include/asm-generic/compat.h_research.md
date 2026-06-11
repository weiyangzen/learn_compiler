# Research: sources/bpf-next/include/asm-generic/compat.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/compat.h`
- Purpose: common 32-bit compat ABI type/layout definitions and argument packing helpers.
- Key symbols/config: `compat_arg_u64*` macros, `compat_*` typedefs, alignment-sensitive `compat_s64/u64`, and IPC/statfs structs like `compat_ipc64_perm`, `compat_msqid64_ds`.
- Dependencies/integration: used by compat syscalls and user/kernel ABI marshalling; behavior depends on endianness and `CONFIG_COMPAT_FOR_U64_ALIGNMENT`.
- Risks/study notes: structure layout here is ABI-critical; changing padding or alignment would break userspace compatibility.
