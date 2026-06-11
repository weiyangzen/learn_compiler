# Research: sources/bpf-next/drivers/acpi/acpica/evglock.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evglock.c`
- Purpose: ACPI Global Lock installation, interrupt-side wakeup, and blocking acquire/release logic.
- Important symbols: `acpi_ev_init_global_lock_handler`, `acpi_ev_remove_global_lock_handler`, static `acpi_ev_global_lock_handler`, `acpi_ev_acquire_global_lock`, `acpi_ev_release_global_lock`.
- Configuration: compiled only when hardware is not reduced; behavior is bypassed when `acpi_gbl_use_global_lock` is false or hardware does not respond.
- Dependencies: fixed-event registration for `ACPI_EVENT_GLOBAL`, OS locks/semaphores/mutexes, interpreter-aware wait helpers (`acpi_ex_system_wait_mutex/semaphore`), and FACS global-lock macros.
- Integration role: presents the firmware global lock as a single-threaded OS-side mutex while still honoring ACPI’s hardware handshake and SCI notification scheme.
- Risks: concurrency is subtle. Acquisition loops release/reacquire a spinlock around semaphore waits, and correct behavior depends on `acpi_gbl_global_lock_pending` and semaphore signaling staying synchronized. Hardware absence is mapped to `AE_OK`, but later users must inspect `acpi_gbl_global_lock_present`.
- Study notes: distinguish the local mutex (`acpi_gbl_global_lock_mutex`) from the firmware hardware lock; ACPICA serializes callers before attempting the actual ACPI handshake.
