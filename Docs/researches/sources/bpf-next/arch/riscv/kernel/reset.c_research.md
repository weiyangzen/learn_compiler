# Research: sources/bpf-next/arch/riscv/kernel/reset.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/reset.c`
Minimal machine reset/poweroff backend. `machine_restart()` delegates to `do_kernel_restart()` then spins forever, while `machine_halt()` and `machine_power_off()` call `do_kernel_power_off()` and fall back to `default_power_off()`.

`pm_power_off` is exported for platform code. Integration role is arch-level fallback when firmware/platform reset handlers are registered elsewhere. Risk is intentionally crude fallback semantics: if no lower layer powers off the machine, execution loops in `wait_for_interrupt()` forever.
