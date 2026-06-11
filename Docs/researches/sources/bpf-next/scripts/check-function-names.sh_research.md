# Research: sources/bpf-next/scripts/check-function-names.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/check-function-names.sh`
- Purpose: rejects object files containing function symbols whose names would create section-name ambiguity under `-ffunction-sections`.
- Important symbols: `nm | awk | grep -E` pipeline filters text/weak text symbols matching reserved prefixes like `startup`, `exit`, `split`, `unlikely`, `hot`, `unknown`.
- Dependencies/integration: intended as a post-compile validation step against `.o` files.
- Risks/study notes: match is name-based only. It emits one error per bad symbol and exits nonzero. Useful to connect with linker script expectations mentioned in the header comment.
