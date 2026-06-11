# Research: sources/bpf-next/tools/testing/selftests/x86/nx_stack.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/nx_stack.c`
- Purpose: verifies that the userspace stack is non-executable when the binary is linked with `-z noexecstack`.
- Important symbols/config: assembly helpers `make_stack1()`/`make_stack2()` fill the stack with `INT3`; state machine in `sigsegv()` advances through stack-clearing and page-by-page execution probes; `sigtrap()` reports executable-stack failure.
- Dependencies: alternate signal stack, `getrlimit/setrlimit`, executable context manipulation via `ucontext_t`, linker flag injected by the Makefile.
- Integration role: direct ABI/security regression test for NX stack enforcement.
- Risks: depends on signal-handler stack sizing and exact register fields (`RDI`/`RIP` vs `EDI`/`EIP`); assumes `SIGSEGV` for NX faults and `SIGTRAP` for executed `INT3`.
- Study notes: the test overwrites the regular stack completely, so the alternate signal stack is essential to survive and continue scanning.
