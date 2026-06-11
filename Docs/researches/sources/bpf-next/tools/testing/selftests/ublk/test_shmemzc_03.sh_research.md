# Research: sources/bpf-next/tools/testing/selftests/ublk/test_shmemzc_03.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_shmemzc_03.sh`
Purpose: extends shmem zero-copy validation through a filesystem stack by formatting and mounting ext4 on the ublk loop device, then running fio verify on a file inside that filesystem. Key flow: identical hugetlbfs setup, 256 MiB backfile, `_mkfs_mount_test /dev/ublkb${dev_id} _run_fio_verify_io --filename=testfile --size=128M --mem=mmaphuge:...`. Integration role: end-to-end coverage from filesystem to block layer to ublk `shmem_zc` to loop backing storage. Risks/study notes: failures can come from mkfs/mount, page sharing, or loop-target correctness, so this is broader but less localized than `_01/_02`.
