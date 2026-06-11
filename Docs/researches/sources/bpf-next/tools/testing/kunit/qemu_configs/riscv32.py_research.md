# Research: sources/bpf-next/tools/testing/kunit/qemu_configs/riscv32.py

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/kunit/qemu_configs/riscv32.py`
Purpose: 32-bit RISC-V config. Important config enables RV32I and virt board settings, uses `qemu_arch='riscv32'`, image `arch/riscv/boot/Image`, and `-machine virt`.

Dependency is `QemuArchParams`. Integration role is the RV32 counterpart without OpenSBI handling code. Risk/study note: unlike `riscv.py`, there is no firmware existence check here, so boot prerequisites differ by module.
