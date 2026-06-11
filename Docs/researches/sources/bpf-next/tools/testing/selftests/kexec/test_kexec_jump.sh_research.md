# Research: sources/bpf-next/tools/testing/selftests/kexec/test_kexec_jump.sh

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kexec/test_kexec_jump.sh`
- Purpose: wrapper for the kexec jump binary with environment gating around root, config presence, and secure-boot/IMA-arch-policy incompatibility.
- Important symbols/config: sources `kexec_common_lib.sh`, checks `CONFIG_KEXEC_JUMP`, `CONFIG_IMA_APPRAISE`, `CONFIG_IMA_ARCH_POLICY`, skips when secure boot and arch policy are both enabled.
- Dependencies: compiled `./test_kexec_jump`.
- Integration role: converts the raw binary into a selftest with proper skip/pass/fail policy.
- Risks: comments note that common failure mode is a kernel crash; userspace only reports if control returns.
- Study notes: success path is simple: run binary, interpret zero exit as pass.
