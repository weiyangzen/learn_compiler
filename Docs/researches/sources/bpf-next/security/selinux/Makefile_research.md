# Research: sources/bpf-next/security/selinux/Makefile

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/selinux/Makefile`
- Purpose: SELinux build recipe, including generated headers.
- Important symbols/config: `obj-$(CONFIG_SECURITY_SELINUX) := selinux.o`; `ccflags-y` adds SELinux include roots; `selinux-y` lists core objects; conditional additions for XFRM, NetLabel, InfiniBand, and IMA; generated headers `flask.h` and `av_permissions.h` built by host tool `genheaders`.
- Dependencies/integration: all SELinux C objects depend on generated `flask.h`; host build uses `genheaders.c` with headers under `security/selinux/include`.
- Risks/study notes: this Makefile encodes a generated-header dependency workaround for older `make`; the comments explain where grouped-target support would simplify it.
