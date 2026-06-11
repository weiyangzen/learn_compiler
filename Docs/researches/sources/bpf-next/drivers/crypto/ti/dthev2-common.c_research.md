# Research: sources/bpf-next/drivers/crypto/ti/dthev2-common.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/ti/dthev2-common.c`
Provides shared DTHE device plumbing: global device list management, `dthe_get_dev()` transform-to-device binding, `dthe_copy_sg()` SG cloning, DMA channel acquisition/config, probe/remove, and AES algorithm registration. Integration is platform-driver centric: probe maps registers, initializes DMA and a single `crypto_engine`, then registers algorithms from `dthev2-aes.c`. The main study point is lifecycle ordering across probe, device-list publication, and algorithm registration; notable risk is that `dthe_get_dev()` uses `list_first_entry()` on the global list with no explicit empty-list guard, so correctness depends on transforms only existing after successful probe.
