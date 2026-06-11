# Research: sources/bpf-next/scripts/gcc-plugins/gcc-common.h

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gcc-plugins/gcc-common.h`
Compatibility shim for GCC plugins across many GCC releases: it centralizes GCC internal includes, compatibility macros, pass-registration helpers, and wrapper functions for trees, GIMPLE, cgraph/varpool, and IPA. Important symbols are `build_const_char_string()`, `add_type_attr()`, `PASS_INFO`, the cgraph/varpool wrapper macros, and GCC-version guards like `BUILDING_GCC_VERSION < 16000`. Its integration role is foundational: every plugin here depends on it to normalize API drift. Main risk is silent breakage when GCC internals move again, because this header aliases many internal names/macros and assumes specific data-model details such as tree sizes and pass flags.
