# Research: sources/bpf-next/arch/xtensa/lib/usercopy.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/usercopy.S`
- Purpose: `__xtensa_copy_user`, the low-level copy-to/from-user primitive returning bytes not copied.
- Key symbols/config: mirrors `memcpy` structure but every access is wrapped with `EX(10f)` and a `.fixup` computes `original_len - bytes_copied`. Preserves original length in `a11` for error accounting.
- Dependencies/integration: core usercopy infrastructure; alignment logic and unaligned-source reconstruction match the generic Xtensa copy strategy.
- Risks/study notes: error-return semantics are crucial and differ from many libc-like helpers. The function is intentionally separate from `memcopy.S` because Xtensa HAL patching must not overwrite user-access-specific behavior.
