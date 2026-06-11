# Research: sources/bpf-next/scripts/gcc-plugins/gcc-generate-simple_ipa-pass.h

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gcc-plugins/gcc-generate-simple_ipa-pass.h`
Template for `simple_ipa_opt_pass` generation with the same include-time configuration contract as the other pass generators. Important outputs are the `SIMPLE_IPA_PASS`-typed `pass_data`, generated subclass, and factory. It integrates passes that need IPA scheduling but not the full summary/transform callback set of `ipa_opt_pass_d`. Risk is mostly maintainability: this relies on exact GCC class names and constructors, so GCC API drift lands here first.
