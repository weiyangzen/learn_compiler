# Research: sources/bpf-next/fs/btrfs/send.h

Source group: `group-003543-b6777fbf1739`
Grouped report: `Docs/researches/groups/group-003543-b6777fbf1739_research.md`

## `sources/bpf-next/fs/btrfs/send.h`

Defines the send-stream wire ABI and the public kernel entrypoint for this subsystem. It is the contract layer between `send.c` and stream consumers/receivers.

Important symbols/configuration:
- `BTRFS_SEND_STREAM_MAGIC` and `BTRFS_SEND_STREAM_VERSION` define stream identity and max protocol version; version 3 is only enabled under `CONFIG_BTRFS_EXPERIMENTAL`, otherwise max is 2.
- `BTRFS_SEND_BUF_SIZE_V1` and `BTRFS_SEND_BUF_SIZE_V2` encode protocol-specific sender buffering assumptions; v2 is sized for headers plus max compressed extent payload.
- Packed wire structs are `btrfs_stream_header`, `btrfs_cmd_header`, and `btrfs_tlv_header`.
- `enum btrfs_send_cmd` assigns stable numeric opcodes, with explicit maxima `BTRFS_SEND_C_MAX_V1/V2/V3`.
- The attribute enum similarly versions the TLV namespace, including the v2 special rule that `BTRFS_SEND_A_DATA` is terminal and lengthless in-command, plus v2 encoded-write fields and v3 verity fields.
- Declares `long btrfs_ioctl_send(struct btrfs_root *send_root, const struct btrfs_ioctl_send_args *arg);`.

Dependencies and integration role:
- Pulls basic kernel type/size/alignment headers and relies on `BTRFS_MAX_COMPRESSED` from surrounding Btrfs headers.
- Consumed by `send.c` to gate protocol features and construct the wire format; also effectively defines what a userspace receiver must parse.

Risks and study notes:
- Enum values and packed struct layout are ABI-sensitive; renumbering or reshaping is incompatible.
- The `BTRFS_SEND_A_DATA` v2 encoding rule is easy to miss and directly affects parser/sender correctness.
- Version cutoffs are central to feature gating: v1 ends at `UPDATE_EXTENT`, v2 adds `FALLOCATE/FILEATTR/ENCODED_WRITE`, v3 adds `ENABLE_VERITY`.
- Because max protocol version is compile-time conditional, code using “latest” must account for kernels built without experimental support.
