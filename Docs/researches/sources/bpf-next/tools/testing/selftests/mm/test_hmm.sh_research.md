# Research: sources/bpf-next/tools/testing/selftests/mm/test_hmm.sh

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/test_hmm.sh`
Purpose: small wrapper script that validates prerequisites, loads the `test_hmm` kernel module, runs `hmm-tests`, and unloads the module. Important configuration is optional `spm_addr_dev0`/`spm_addr_dev1` module parameters and the single exposed mode `smoke`. Dependencies are root, `modprobe`, a built `CONFIG_TEST_HMM=m` module, and the local `hmm-tests` binary. Integration role: category wrapper for `run_vmtests.sh` so HMM tests participate in CI selection.
