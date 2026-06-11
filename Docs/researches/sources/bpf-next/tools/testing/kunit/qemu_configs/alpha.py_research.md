# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/alpha.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/alpha.py`
Purpose: QEMU parameters for Alpha KUnit boots. Important config: `linux_arch='alpha'`, serial console via `CONFIG_SERIAL_8250*`, kernel image `arch/alpha/boot/vmlinux`, cmdline `console=ttyS0`.

Dependency is `QemuArchParams`. Integration role is declarative arch registration consumed by launcher code. Risk/study note: empty `extra_qemu_params` means defaults must already be sufficient for Alpha emulation.
