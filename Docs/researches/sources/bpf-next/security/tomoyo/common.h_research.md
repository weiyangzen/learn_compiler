# Research: sources/bpf-next/security/tomoyo/common.h

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/common.h`
- Purpose: master header defining TOMOYO enums, core structs, shared globals, function prototypes, and a few key inline helpers/macros.
- Important symbols/config: policy/action enums (`tomoyo_mac_index`, ACL type enums, profile/mode enums, group/transition/stat enums), interface enum (`tomoyo_securityfs_interface_index`), and `TOMOYO_RETRY_REQUEST`.
- Key data structures: `tomoyo_request_info` carries all permission-check context; `tomoyo_path_info` / `tomoyo_name_union` / `tomoyo_number_union` / `tomoyo_ipaddr_union` model canonicalized policy operands; `tomoyo_condition` stores packed variable-length condition payloads; `tomoyo_domain_info`, `tomoyo_profile`, `tomoyo_policy_namespace`, and `tomoyo_io_buffer` are the central runtime objects.
- Dependencies: kernel VFS, networking, LSM, cred, poll, mount, exec, and SRCU infrastructure headers; almost every TOMOYO `.c` file includes this header.
- Integration role: establishes ABI-like internal contracts across files, especially enum ordering and packed memory layouts that multiple files assume when printing, parsing, matching, or GC-ing objects.
- Risks: many arrays in `.c` files are indexed directly by these enums, so ordering changes are dangerous; packed trailing-layout structs (`tomoyo_condition`) are manually walked in several places; `list_for_each_cookie` and `tomoyo_task()` encapsulate nontrivial concurrency/layout assumptions.
- Study notes: use this file as the index for the subsystem; when reading implementation files, map each permission path back to `tomoyo_request_info.param.*` and the matching ACL struct defined here.
