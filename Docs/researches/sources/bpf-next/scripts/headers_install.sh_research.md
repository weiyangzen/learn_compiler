# Research: sources/bpf-next/scripts/headers_install.sh

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/headers_install.sh`
- Purpose: sanitizes kernel headers for user-space export.
- Important flow: validates arguments and SPDX text, rewrites/removes kernel-only annotations with `sed`, runs `scripts/unifdef -U__KERNEL__ -D__EXPORTED_HEADERS__`, then scans the result for leaked `CONFIG_*` identifiers.
- Important rewrites: strips `__user/__force/__iomem`, removes `linux/compiler.h`, rewrites `__packed` to `__attribute__((packed))`, and wraps `inline/asm/volatile` as `__inline__/__asm__/__volatile__`.
- Dependencies/integration: part of headers-install flow; expects `scripts/unifdef` and a sed with `-E`. Output is a transformed header suitable for user space.
- Risks/study notes: this is text-rewrite based, so unusual formatting or macro layering can be fragile. The final `CONFIG_*` leak detector is also textual, not semantic.
