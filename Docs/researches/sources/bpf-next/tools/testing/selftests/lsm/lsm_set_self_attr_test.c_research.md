# Research: sources/bpf-next/tools/testing/selftests/lsm/lsm_set_self_attr_test.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/lsm/lsm_set_self_attr_test.c`
Purpose: negative-path coverage for `lsm_set_self_attr()`.

Important symbols/configuration: tests null context, too-small size, nonzero/invalid flags, and invalid attribute bit combinations; preloads a current context when attr-capable LSMs exist.

Dependencies: `common.h` wrappers, `lsm_get_self_attr()` as setup step, kselftest harness.

Integration role: narrower companion to get/list tests, focusing on syscall argument validation rather than successful mutation.

Risks: does not assert exact errno values in most cases; no positive-path setting test, likely because setting labels safely is environment-dependent.

Study notes: useful mostly as ABI guardrail coverage, not policy-behavior coverage.
