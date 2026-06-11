# Research: sources/bpf-next/tools/testing/selftests/size/Makefile

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/size/Makefile`
Purpose: builds an ultra-small static freestanding binary `get_size`. Important configuration: `-static -ffreestanding -nostartfiles -s`, with `TEST_GEN_PROGS := get_size`. Dependencies/integration: delegates run/install behavior to `lib.mk`. Risks/study notes: the flags are the point of the test; normal libc startup is intentionally avoided.
