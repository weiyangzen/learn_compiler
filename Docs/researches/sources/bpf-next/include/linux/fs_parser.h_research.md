# Research: sources/bpf-next/include/linux/fs_parser.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fs_parser.h`
Purpose: declarative filesystem mount parameter parser interface.
Key symbols/config: `struct constant_table`, `struct fs_parameter_spec`, `struct fs_parse_result`, parser function type `fs_param_type`, built-in validators (`fs_param_is_bool/u32/...`), `__fs_parse()`, `fs_lookup_param()`, `lookup_constant()`, and `fsparam_*` descriptor macros.
Dependencies/integration: sits on top of `fs_context`; filesystems define spec arrays and call `fs_parse()` from their `parse_param` implementations.
Risks/study notes: option specs are compact but flag-sensitive (`fs_param_neg_with_no`, `fs_param_can_be_empty`, deprecation). `CONFIG_VALIDATE_FS_PARSER` only validates descriptions when enabled, so malformed tables may otherwise fail later.
