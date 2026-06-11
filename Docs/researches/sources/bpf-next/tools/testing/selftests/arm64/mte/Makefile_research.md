# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/Makefile

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/Makefile`
- Purpose: build control for MTE selftests, with compiler capability probing for `-march=armv8.5-a+memtag`.
- Important config: `CFLAGS += -std=gnu99 -I. -pthread`, `SRCS` excludes `mte_common_util.c`, `TEST_GEN_PROGS := $(PROGS)` only when `mte_cc_support == 1`.
- Dependencies: top-level `lib.mk`; GCC probe shell command; `mte_helper.S` and common util are linked into every generated program.
- Integration role: gates compilation on toolchain support, avoiding meaningless build failures on non-MTE-capable compilers.
- Risks/study notes: clang path assumes all supported clang versions understand MTE; that is a policy choice worth revisiting if toolchain support broadens.
