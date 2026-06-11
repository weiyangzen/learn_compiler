# Research: sources/bpf-next/lib/crypto/memneq.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/memneq.c`
- Purpose: constant-time memory inequality primitive used by crypto verification code.
- Important symbols/config: `__crypto_memneq_generic()`, special-case `__crypto_memneq_16()`, exported `__crypto_memneq()`. `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` selects wider loads.
- Dependencies/integration: public callers are expected to use the `crypto_memneq` wrapper from `<crypto/utils.h>`.
- Risks/study notes: returns nonzero-on-difference rather than boolean equality. `OPTIMIZER_HIDE_VAR()` is central to keeping compilers from collapsing the constant-time accumulation.
