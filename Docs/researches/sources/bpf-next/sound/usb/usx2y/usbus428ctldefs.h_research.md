# Research: sources/bpf-next/sound/usb/usx2y/usbus428ctldefs.h

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/usbus428ctldefs.h`
- Purpose: shared-memory/control ABI definitions for US-428 control surface data, output updates, and light/volume messages.
- Important symbols/configuration: enums for faders/transport bits, `struct us428_ctls`, `struct us428_p4out`, ring-buffer counts `N_US428_CTL_BUFS` / `N_US428_P4OUT_BUFS`, and `struct us428ctls_sharedmem`.
- Dependencies/integration: used by hwdep mmap/poll code and interrupt handler code that snapshots control inputs and emits output updates over pipe 4.
- Risks/study notes: this is effectively a user/kernel ABI but the structs are not explicitly packed; because fields are mostly `unsigned char` and `int`, layout assumptions should be checked against userspace consumers.
