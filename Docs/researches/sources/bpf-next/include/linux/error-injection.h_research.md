# Research: sources/bpf-next/include/linux/error-injection.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/error-injection.h`
Thin wrapper for function error-injection support. With `CONFIG_FUNCTION_ERROR_INJECTION`, it exposes `within_error_injection_list()` and `get_injectable_error_type()`; otherwise it stubs them to `false` and `-EOPNOTSUPP`. Dependency is `asm-generic/error-injection.h` plus errno/compiler helpers. Integration is fault-injection and test/debug infrastructure deciding whether a function may synthesize failures and of what type. Risk is low; the main subtlety is that production builds may compile in callers against no-op stubs.
