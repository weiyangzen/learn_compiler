# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/arm.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/arm.py`
Purpose: ARM KUnit-on-QEMU definition. Important config: `CONFIG_ARCH_VIRT`, PL010/PL011 serial console support, `qemu_arch='arm'`, zImage path, `console=ttyAMA0`, and `-machine virt`.

Dependency is the shared dataclass. Integration role is ensuring both kernel config and QEMU machine choice align. Risk/study note: serial config is intentionally redundant across PL010 and PL011, likely to cover varying virt console behavior.
