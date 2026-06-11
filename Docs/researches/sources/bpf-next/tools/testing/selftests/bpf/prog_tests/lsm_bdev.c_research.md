# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lsm_bdev.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lsm_bdev.c`
- Purpose: integration test for BPF LSM block-device integrity hooks around `dm-verity` setup and `security_bdev_setintegrity()`.
- Important symbols/config: helper `run_cmd()` shells out to `modprobe`, `losetup`, `veritysetup`, `dmsetup`; `struct verity_info` mirrors the BPF-side map value; test verifies `has_roothash`, `sig_valid`, `setintegrity_cnt`, and `alloc_count`.
- Dependencies/integration: requires root, loop devices, `dm-verity`, `veritysetup`, temporary images in `/tmp`, and `lsm_bdev.skel.h`.
- Risks/study notes: highly environment-dependent and shell-command heavy; useful example of selftests that drive real storage stack state, but also fragile to host tooling/module availability.
