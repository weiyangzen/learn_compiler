# Research: sources/bpf-next/include/linux/keyctl.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/keyctl.h`
- Purpose: kernel-side companion to `<uapi/linux/keyctl.h>` for public-key operations mediated by keys.
- Important symbols/config: `struct kernel_pkey_query` describes capability/size limits; `enum kernel_pkey_operation` enumerates encrypt/decrypt/sign/verify; `struct kernel_pkey_params` packages operation parameters, including encoding/hash names and dual-use `out_len`/`in2_len`.
- Integration role: this header gives internal code a typed way to talk about asymmetric key operations without exposing implementation here.
- Dependencies/risks/study notes: depends on `struct key` from elsewhere but does not include `key.h`; include ordering matters. The bitfield `op : 8` and the union field reuse make layout assumptions explicit; callers need to set the correct union member for the chosen operation.
