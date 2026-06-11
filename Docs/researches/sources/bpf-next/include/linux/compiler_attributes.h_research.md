# Research: sources/bpf-next/include/linux/compiler_attributes.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/compiler_attributes.h`
Purpose: canonical catalog of mostly unconditional compiler attribute wrappers used across the kernel.

- Important symbols: wrappers like `__aligned`, `__always_inline`, `__cleanup`, `__printf`, `__section`, `__packed`, `__used`, `__must_check`, `fallthrough`, `noinline`, `__noreturn`, `__disable_sanitizer_instrumentation`, and many optional `__has_attribute`-gated forms.
- Configuration: mostly compiler-capability based, not Kconfig-based.
- Dependencies: relies on `__has_attribute` support being available via earlier compiler setup.
- Integration role: shared vocabulary so the rest of the tree can express attributes portably without compiler/version litter.
- Risks: some wrappers intentionally become empty on unsupported compilers, so semantics may vary by toolchain. `__deprecated` is intentionally blanked to suppress warnings globally.
- Study notes: this is the low-level attribute dictionary; policy-heavy combinations live in `compiler_types.h` and `compiler-{gcc,clang}.h`.
