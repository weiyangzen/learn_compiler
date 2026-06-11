# Research: sources/bpf-next/tools/bootconfig/test-bootconfig.sh

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bootconfig/test-bootconfig.sh`
- Purpose: end-to-end regression script for the bootconfig binary.
- Important coverage: basic show/apply/delete flows, initrd size/alignment math, idempotent reapply, checksum/error-message expectations, max node/file size boundaries, `+=` vs `:=`, quote preservation, repeated trees, trailing-space behavior, parse line/column reporting, and sample good/bad config corpora.
- Important symbols/functions: `xpass()`/`xfail()` wrap expected-success/expected-failure cases and count failures; generated temp files emulate initrd and config inputs.
- Dependencies: `bootconfig` executable, shell utilities (`dd`, `awk`, `base64`, `wc`, `diff`, `grep`), and `samples/` test data referenced by glob.
- Integration role: primary black-box validation for `tools/bootconfig`.
- Risks/study notes: assumes GNU-ish tool behavior (`base64 -w0`, `mktemp` templates, `expr` arithmetic); tests validate observable CLI behavior, not internal XBC tree invariants.
