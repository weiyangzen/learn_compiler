# Research: sources/bpf-next/include/uapi/linux/blk-crypto.h

Source group: `group-003866-f1fca787f443`
Grouped report: `Docs/researches/groups/group-003866-f1fca787f443_research.md`

## `sources/bpf-next/include/uapi/linux/blk-crypto.h`
Purpose: UAPI for block-device key management ioctls related to inline/block-layer crypto.

Important symbols/configuration: Argument structs `blk_crypto_import_key_arg`, `blk_crypto_generate_key_arg`, `blk_crypto_prepare_key_arg`; ioctl numbers `BLKCRYPTOIMPORTKEY`, `BLKCRYPTOGENERATEKEY`, `BLKCRYPTOPREPAREKEY`. All structs use `__u64` pointer/size fields and reserved space for extension.

Dependencies/integration: Includes `<linux/ioctl.h>` and `<linux/types.h>`. These ioctls share the block-device ioctl namespace and are meant for user space to exchange raw keys, long-term wrapped keys, and ephemeral wrapped keys with block devices.

Risks: Pointer fields are numeric `__u64`, so 32-bit user space and compat handling matter outside this header. Reserved fields must be zeroed/ignored according to kernel-side policy. The comments show tight ioctl-number allocation pressure in block ioctl space.

Study notes: The API is deliberately extensible: reserved arrays and split import/generate/prepare flows suggest long-lived ABI evolution without changing ioctl numbers.
