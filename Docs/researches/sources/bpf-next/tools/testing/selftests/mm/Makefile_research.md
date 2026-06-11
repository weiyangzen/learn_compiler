# Research: sources/bpf-next/tools/testing/selftests/mm/Makefile

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/Makefile`
Purpose: large build matrix for MM selftests, including architecture-conditional binaries, wrappers, generated config probes, and optional modules/libs.

Important symbols/configuration: suppresses builtin rules, sets global `CFLAGS/LDLIBS`, enumerates extensive `TEST_GEN_FILES`, `TEST_PROGS`, and `TEST_FILES`; probes `ARCH`, `CAN_BUILD_I386`, `CAN_BUILD_X86_64`, `CAN_BUILD_WITH_NOPIE`; generates `local_config.mk`/`local_config.h` via `check_config.sh`; conditionally warns on missing liburing or `Module.symvers`.

Dependencies: kernel tree layout, `../x86/check_cc.sh`, liburing optionally, libnuma/libcap for some binaries, `../lib.mk`.

Integration role: central build orchestrator for the MM selftest suite, including multilib x86 variants and config-dependent coverage.

Risks: many conditional branches make coverage sensitive to build host capabilities; comments warn against invoking partial make targets due to target-specific linker flags.

Study notes: this file is important for understanding which MM tests are CI-visible versus manual wrappers and how optional library support prunes coverage.
