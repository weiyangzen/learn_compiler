# Research: sources/bpf-next/arch/arm64/tools/gen-kernel-hwcaps.sh

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/arm64/tools/gen-kernel-hwcaps.sh`
- Purpose: derives kernel-internal `KERNEL_HWCAP_*` macros from UAPI `hwcap.h`.
- Key symbols: grep/sed pipeline mapping `HWCAPn_NAME` to `__khwcapn_feature(NAME)`.
- Dependencies/integration: shell generator invoked from `arch/arm64/tools/Makefile`.
- Risks: regex assumes a specific `#define HWCAP...` naming layout.
- Study notes: this script is intentionally thin; almost all semantics come from input naming conventions.
