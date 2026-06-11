# Research: sources/bpf-next/include/uapi/linux/module_signature.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/module_signature.h`
- Purpose: Defines the trailer marker and info block for appended kernel module signatures.
- Important symbols/deps: `MODULE_SIGNATURE_MARKER`, `enum module_signature_type`, and `struct module_signature` with algorithm/hash/id metadata and big-endian `sig_len`.
- Integration/risk/study notes: This is binary-file ABI for signed modules, not a runtime ioctl interface; endianness of `sig_len` and exact section ordering matter for parsers and tooling.
