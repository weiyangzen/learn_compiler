# Research: sources/bpf-next/tools/testing/selftests/dm-verity/test-dm-verity-keyring.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/dm-verity/test-dm-verity-keyring.sh`
Purpose: end-to-end dm-verity keyring exercise covering unsealed/signature-required mode and sealed/default mode. Important flows are module lifecycle (`load_dm_verity_module`, `unload_dm_verity_module`), certificate generation/upload/sealing (`generate_keys`, `generate_named_key`, `upload_named_key`, `seal_keyring`), verity image/signature creation (`create_verity_hash`, `create_detached_signature`, `sign_root_hash_with_key`), and scenario tests for multiple keys, corrupted signatures, sealed-key rejection, and empty sealed keyring behavior. Dependencies are heavy: root, `openssl`, `veritysetup`, `keyctl`, `losetup`, `dmsetup`, `modprobe`, `dmesg`; risk note: it mutates kernel module state, clears dmesg, and relies on runtime probing rather than ksft assertions.
