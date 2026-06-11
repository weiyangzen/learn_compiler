# Research: sources/bpf-next/scripts/gcc-plugins/gcc-generate-rtl-pass.h

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gcc-plugins/gcc-generate-rtl-pass.h`
Boilerplate generator for `rtl_opt_pass` subclasses. Important knobs are `PASS_NAME`, optional `NO_GATE`/`NO_EXECUTE`, and the property/todo flag overrides; output is a `pass_data` block plus `make_<pass>_pass()`. It integrates passes late in the GCC pipeline where plugins need RTL rather than GIMPLE. Main study note is that this header is much simpler and more internally consistent than the GIMPLE/IPA generator variants, so it is a good baseline for understanding the pattern.
