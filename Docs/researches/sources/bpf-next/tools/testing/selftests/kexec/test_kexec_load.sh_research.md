# Research: sources/bpf-next/tools/testing/selftests/kexec/test_kexec_load.sh

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kexec/test_kexec_load.sh`
- Purpose: validates whether classic `kexec_load` is permitted or denied based on secure boot and IMA architecture policy.
- Important symbols/config: root check, `CONFIG_KEXEC`, `CONFIG_IMA_APPRAISE`, `CONFIG_IMA_ARCH_POLICY`, `kexec --load`, `kexec --unload`.
- Dependencies: `kexec` userspace tool and `kexec_common_lib.sh`.
- Integration role: basic enforcement check for the legacy syscall, complementary to the richer `kexec_file_load` test.
- Risks: outcome interpretation is intentionally narrow; it mostly checks the secure-boot + arch-policy combination.
- Study notes: unlike `test_kexec_file_load.sh`, this script does not inspect actual signatures.
