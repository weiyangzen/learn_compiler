# Research: sources/bpf-next/include/linux/genl_magic_struct.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/genl_magic_struct.h`
Purpose: companion metaprogramming header that generates enums, structs, compile-time uniqueness checks, and field helper macros from the same declarative generic-netlink description. Key symbols/configuration: required macros `GENL_MAGIC_FAMILY`, `GENL_MAGIC_VERSION`, `GENL_MAGIC_INCLUDE_FILE`; field macros like `__u32_field`, `__str_field`; generated registration prototypes; and `DRBD_F_REQUIRED/SENSITIVE/INVARIANT`. Dependencies/integration: must be included before/with `genl_magic_func.h` in users of this codegen pattern. Risks/study notes: correctness depends on disciplined macro staging and unique op/attribute numbers; the generated ABI is only as stable as the external include description.
