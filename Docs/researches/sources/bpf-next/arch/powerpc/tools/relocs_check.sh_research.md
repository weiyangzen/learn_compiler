# Research: sources/bpf-next/arch/powerpc/tools/relocs_check.sh

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/tools/relocs_check.sh`
- Purpose: wraps the generic kernel relocation checker and filters out relocation types that are acceptable on PowerPC.
- Important symbols/config: passes through to `${srctree}/scripts/relocs_check.sh`, then excludes a whitelist including `R_PPC64_RELATIVE`, `R_PPC64_UADDR64`, `R_PPC_ADDR16_*`, and `R_PPC_NONE`.
- Dependencies: top-level script, shell, `grep`, `wc`.
- Integration role: architecture-specific post-processing so build logs only warn on suspicious relocations.
- Risks: whitelist maintenance is manual; newly acceptable relocation types would show as warnings until added.
- Study notes: this file is short but encodes ABI/toolchain expectations about which relocations may legitimately survive in `vmlinux`.
