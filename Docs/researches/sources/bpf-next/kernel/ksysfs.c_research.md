# Research: sources/bpf-next/kernel/ksysfs.c

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/ksysfs.c`
Purpose: creates `/sys/kernel` and attaches miscellaneous kernel-wide sysfs attributes and a raw `.notes` binary export.

Important symbols/configuration:
- Global exported kobject: `kernel_kobj`.
- Read-only attrs: `uevent_seqnum`, `cpu_byteorder`, `address_bits`, `fscaps`, optional `vmcoreinfo`.
- Optional writable attrs: `uevent_helper`, `profiling`, `rcu_expedited`, `rcu_normal`.
- Binary attr: `notes` exposing `__start_notes..__stop_notes`.
- Init entry: `ksysfs_init()`.

Dependencies:
- Hooks into uevent state, profiling subsystem, vmcore info, file capability state, and RCU tuning globals.
- Other code, including `kheaders.c` and `kexec_core.c`, hangs additional sysfs content off `kernel_kobj`.

Integration role:
- Base container for unrelated kernel-global sysfs controls and metadata.

Risks:
- Writable knobs directly mutate global behavior; some rely on minimal validation (`kstrtoint`, string copy).
- Initialization failure tears down partially created sysfs state and logs one error path.

Study notes:
- `kernel_kobj` is a key integration point reused by many subsystems.
