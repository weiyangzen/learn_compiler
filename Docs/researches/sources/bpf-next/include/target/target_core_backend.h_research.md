# Research: sources/bpf-next/include/target/target_core_backend.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/target/target_core_backend.h`
- Purpose: backend-device contract for target-core. It describes how storage backends attach HBAs, allocate/configure devices, parse/execute SCSI commands, expose configfs attributes, and report device capabilities.
- Important symbols/configuration: `TRANSPORT_FLAG_PASSTHROUGH*` declare backend behavior classes. `struct target_backend_ops` is the main vtable with lifecycle, configfs, command parsing, geometry/capability, protection-information, and attribute group hooks. `struct exec_cmd_ops` narrows execution callbacks used by SBC parsing.
- Dependencies/integration: builds on `target_core_base.h` for `se_device`, `se_cmd`, `sense_reason_t`, PR/TMR enums, and T10 structures. Helper declarations like `spc_parse_cdb()`, `sbc_parse_cdb()`, and `transport_generic_map_mem_to_cmd()` are reusable core services for backend implementations.
- Integration role: backends register through `transport_backend_register()`, then target-core uses their ops to configure devices and drive command execution/completion paths.
- Risks/study notes: the interface mixes configfs administration, inquiry/VPD emulation, and data path execution, so backend implementations must preserve cross-field consistency. Protection-information callbacks (`init_prot`, `format_prot`, `free_prot`) and passthrough flags are especially sensitive because they change command handling semantics.
