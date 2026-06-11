# Research: sources/bpf-next/tools/testing/selftests/ublk/test_batch_03.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_batch_03.sh`
Purpose: complements the previous test with the inverse mapping, one thread servicing four queues (`--nthreads 1 -q 4`). Important symbols: `_add_ublk_dev -t loop -q 4 --nthreads 1` and the same fio workload shape. Integration role: hits the other major branch of `ublk_batch_setup_map()`. Study note: again this is a behavioral liveness test rather than a structural assertion test.
