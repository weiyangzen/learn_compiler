# Research: sources/bpf-next/arch/um/kernel/reboot.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/reboot.c`
Purpose: UML machine restart/poweroff/halt cleanup path. Important symbols: `uml_cleanup()`, `kill_off_processes()`, `machine_restart()`, `machine_power_off()`, `register_power_off()`, exported `pm_power_off`. Dependencies: task list traversal, `find_lock_task_mm()`, UML host hooks `os_kill_ptraced_process()`, `reboot_skas()`, `halt_skas()`, and `do_uml_exitcalls()`. Integration role: ensures host-side traced child processes are killed before handing control to skas reboot/halt logic and registers a sys-off handler for poweroff mode. Risks/study notes: cleanup assumes `mm->context.id.pid` is the authoritative host PID; races during task teardown are handled via `find_lock_task_mm()`, but host-child liveness still matters.
