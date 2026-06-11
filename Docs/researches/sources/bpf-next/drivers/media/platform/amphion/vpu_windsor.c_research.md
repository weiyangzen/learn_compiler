# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_windsor.c

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_windsor.c`
Firmware-specific backend for the Windsor encoder core, implementing the `vpu_iface_ops` contract for RPC layout, command/message translation, stream buffer management, and encode parameter marshaling. Important symbols are the Windsor-side shared structs (`windsor_iface`, `windsor_ctrl_iface`, `vpu_enc_*` structs), the command/message maps (`windsor_cmds`, `windsor_msgs`), and functions like `vpu_windsor_init_rpc()`, `vpu_windsor_pack_cmd()`, `vpu_windsor_unpack_msg_data()`, and `vpu_windsor_set_encode_params()`. It integrates with generic Amphion code through `vpu_shared_addr`, V4L2 pixel/control enums, and helper functions such as `vpu_session_encode_frame()` and color conversion helpers. Risks: the file hardcodes firmware memory layout and many undocumented parameter blocks, uses physical/boot-relative addresses directly, appears to ignore return values from `set_profile`/`set_level`, and computes `frame_rate` as `denominator / numerator`, which is worth checking against expected units.
