# Research: sources/bpf-next/crypto/algboss.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/algboss.c`
Implements the crypto manager’s background work for template instantiation and self-tests. It reacts to crypto notifier events by spawning kernel threads that either probe templates from larval names or run `alg_test()` on newly registered algorithms.

Important symbols: `cryptomgr_schedule_probe()`, `cryptomgr_probe()`, `cryptomgr_schedule_test()`, `cryptomgr_test()`, and `cryptomgr_notify()`. `cryptomgr_param` parses a template name like `foo(bar,baz)` into synthetic netlink-style attributes for `tmpl->create()`.

Dependencies include notifier registration, kthreads, larval/test machinery from the core registry, and `alg_test()` from elsewhere in the crypto test infrastructure. It is the bridge between algorithm registration and delayed instantiation/self-test execution.

Risks/study notes: template-name parsing is hand-rolled and recursive-parenthesis aware but narrow. Failures are reported by completing the larval with `ERR_PTR(err)`. Self-test execution is conditioned on `CONFIG_CRYPTO_SELFTESTS`.
