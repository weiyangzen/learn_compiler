# Research: sources/bcc/src/cc/export/bpf_workaround.h

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/export/bpf_workaround.h`
Purpose: embedded header snippet that patches kernel/header/compiler mismatches before BCC compiles BPF C. It force-defines `__HAVE_BUILTIN_BSWAP{16,32,64}__` and restores `KASAN_SHADOW_SCALE_SHIFT` for `__aarch64__` when newer kernels moved that definition out of headers into Makefiles. Dependencies are purely preprocessor-level on kernel config macros such as `CONFIG_KASAN_SW_TAGS` and `CONFIG_KASAN_GENERIC`. Integration role: `loader.cc` injects this virtual header into every compilation, so downstream headers in `helpers.h` and kernel includes see a more consistent macro environment. Risk: values are hard-coded from a specific kernel change; if kernel configs or semantics move again, this workaround can silently become stale.
