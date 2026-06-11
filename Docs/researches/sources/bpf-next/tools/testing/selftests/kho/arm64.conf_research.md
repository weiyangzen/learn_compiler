# Research: sources/bpf-next/tools/testing/selftests/kho/arm64.conf

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kho/arm64.conf`
- Purpose: arm64-specific configuration fragment for the KHO VM test.
- Important symbols/config: `QEMU_CMD`, serial console Kconfig additions for PL010/PL011, `KERNEL_IMAGE="Image"`, `KERNEL_CMDLINE="console=ttyAMA0"`.
- Dependencies: sourced by `vmtest.sh`.
- Integration role: parameterizes arm64 kernel build and QEMU launch details.
- Risks: assumes `qemu-system-aarch64 -M virt -cpu max` availability and a serial console on `ttyAMA0`.
- Study notes: this file contains no logic, only target-specific build/run knobs.
