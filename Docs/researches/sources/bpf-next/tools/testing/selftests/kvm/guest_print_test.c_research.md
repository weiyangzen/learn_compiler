# Research: sources/bpf-next/tools/testing/selftests/kvm/guest_print_test.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/guest_print_test.c`
Purpose: verifies `GUEST_PRINTF` and formatted guest assert messages across multiple integer/string/pointer formats and buffer-length limits. Important symbols: `TYPE_LIST` macro expansion, generated host helpers `test_type_*`, guest switch on `vals.type`, `run_test()`, and limit case `guest_code_limits()`. Dependencies/integration: uses ucall transport (`UCALL_PRINTF`, `UCALL_ABORT`, `UCALL_DONE`) and an open-coded `do_vcpu_run()` to inspect intentional guest asserts instead of treating them as framework failures. Risks/study notes: float/double are intentionally unsupported; assert matching only checks that the expected formatted suffix appears at the end of the larger abort message; overlong printf payloads are expected to abort.
