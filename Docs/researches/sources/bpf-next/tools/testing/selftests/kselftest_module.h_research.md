# Research: sources/bpf-next/tools/testing/selftests/kselftest_module.h

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest_module.h`
- Purpose: helper macros for kernel-module-based selftests loaded by kselftest.
- Important symbols: `KSTM_MODULE_GLOBALS()`, `KSTM_CHECK_ZERO(x)`, `kstm_report()`, `KSTM_MODULE_LOADERS(__module)`, and `MODULE_INFO(test, "Y")`.
- Dependencies/integration: depends on in-kernel module APIs (`module_init`, `module_exit`, `pr_info`, `add_taint`); expects a `selftest()` function in the including module.
- Integration role: standardizes pass/fail/skipped accounting and taints the kernel with `TAINT_TEST` when the module is loaded.
- Risks: simplistic check model (`KSTM_CHECK_ZERO`) only treats zero as success; globals are `__initdata`, so intended lifetime is module-init only.
- Study notes: `kstm_report()` defines the externally visible success contract: module init returns `0` on success, `-EINVAL` on any failure.
