# Research: sources/bpf-next/kernel/bpf/btf_iter.c

Source group: `group-003900-81b965a13813`
Grouped report: `Docs/researches/groups/group-003900-81b965a13813_research.md`

## `sources/bpf-next/kernel/bpf/btf_iter.c`
Purpose: thin kernel build shim that directly includes `../../tools/lib/bpf/btf_iter.c`, reusing shared BTF iterator implementation instead of maintaining a duplicate kernel-local copy.

Important symbols/configuration:
- No local symbols beyond the translation-unit include.
- Licensing is dual `(LGPL-2.1 OR BSD-2-Clause)`, matching the imported shared-source model.

Dependencies and integration role:
- Depends entirely on the libbpf-side source file under `tools/lib/bpf`.
- Acts as a bridge so kernel tree code can compile the shared iterator logic into the kernel/BPF build.

Risks:
- Relative include path couples kernel build layout to `tools/lib/bpf`.
- Any assumptions inside the shared file about userspace/kernel environment must be carefully maintained; wrapper itself adds no adaptation layer.
- Divergence risk is inverted here: this avoids code drift locally, but changes in shared code immediately affect kernel behavior.

Study notes:
- Real implementation is not in this snippet; analysis must continue in `tools/lib/bpf/btf_iter.c`.
- Treat this file as a source-sharing boundary, not a logic owner.
