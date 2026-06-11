# Research: sources/babeltrace/src/plugins/ctf/fs-src/fs.hpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-src/fs.hpp`
- Purpose: declares the persistent state for the filesystem source component, its per-port and per-iterator data, and public helper APIs.
- Important symbols: `ctf_fs_trace`, `ctf_fs_port_data`, `ctf_fs_component`, `ctf_fs_msg_iter_data`, `ctf_fs_component_create_ctf_fs_trace()`, `read_src_fs_parameters()`, `ctf_fs_make_port_name()`, and all component/message iterator hook declarations.
- Dependencies/config: ties together trace metadata parse results (`MetadataStreamParser::ParseRet`), `ctf_fs_ds_file_group`, `ctf::src::MsgIter`, and clock-class configuration (`ClkClsCfg`).
- Integration role: defines the ownership graph for the plugin. `ctf_fs_component` owns the trace and port data; `ctf_fs_trace` owns stream groups; iterator data keeps weak pointers back into those structures.
- Risks: many fields are explicitly weak pointers, so lifetime depends on component teardown ordering; `ctf_fs_msg_iter_data` can stash a saved error/status pair between `next()` calls, which is subtle but required by the downstream batching contract.
- Study notes: `ctf_fs_trace::parseMetadata()` memoizes the parser result in `_mParseRet`; later methods assume metadata was parsed and assert accordingly.
