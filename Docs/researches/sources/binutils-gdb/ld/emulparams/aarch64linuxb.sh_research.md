# Research: sources/binutils-gdb/ld/emulparams/aarch64linuxb.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64linuxb.sh`
Purpose: Big-endian Linux LP64 wrapper. Key config: sources `aarch64linux.sh`, sets big-endian output and `/lib/ld-linux-aarch64_be.so.1`. Dependencies/integration: endian-specific Linux userland flavor. Risks/study: runtime-loader path is part of the ABI; this file is where BE Linux diverges materially.
