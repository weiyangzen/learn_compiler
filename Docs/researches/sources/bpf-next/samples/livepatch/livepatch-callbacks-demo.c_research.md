# Research: sources/bpf-next/samples/livepatch/livepatch-callbacks-demo.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/livepatch/livepatch-callbacks-demo.c`
- Purpose: livepatch module demonstrating object-level pre/post patch and unpatch callbacks for vmlinux and module targets.
- Key symbols: module param `pre_patch_ret`; `callback_info()` prints whether the object is `vmlinux` or a module and its module state; `objs[]` defines callback-bearing targets, and patches `busymod_work_func` with `patched_work_func`.
- Dependencies/integration: uses `struct klp_patch`, `klp_object`, `klp_func`, and `klp_enable_patch()`; intended to be exercised alongside the support modules.
- Risks/study notes: `pre_patch_ret` can intentionally block a target module from loading/patching; this file is a good study reference for livepatch object callbacks without much function-replacement complexity.
