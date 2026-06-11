# Research: sources/bpf-next/tools/testing/selftests/kexec/test_kexec_file_load.sh

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kexec/test_kexec_file_load.sh`
- Purpose: validates `kexec_file_load` behavior under combinations of secure boot, IMA policy, PE signature requirements, IMA xattr signatures, and appended module signatures.
- Important symbols: `is_ima_sig_required()`, `check_for_pesig()`, `check_for_imasig()`, `check_for_modsig()`, `kexec_file_load_test()`.
- Dependencies/config: sources `kexec_common_lib.sh`, requires `kexec`, `pesign`, `getfattr`, kernel config extraction, IMA policy readability, and `/boot/vmlinuz-$(uname -r)`.
- Integration role: policy-aware integration test for signed-kernel enforcement on the `kexec_file_load` syscall path.
- Risks: heavily environment-sensitive; several branches interpret failure messages heuristically by grepping command stderr. Missing helper tools cause SKIP rather than partial coverage.
- Study notes: the script distinguishes three signature channels: PE, IMA xattr, and appended modsig.
