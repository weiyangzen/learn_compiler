# Research: sources/bpf-next/arch/x86/kernel/cpu/microcode/internal.h

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/microcode/internal.h`
Shared internal interface between the generic microcode core and vendor backends. It defines `enum ucode_state`, `struct microcode_ops`, `struct early_load_data`, CPUID vendor helpers usable before `boot_cpu_data` is stable, and vendor-conditional entry points. Integration role is high: all microcode source files rely on these contracts for early load, late load, and debug behavior (`ucode_dbg`). The main study note is that the backend API is intentionally small: request firmware, collect CPU info, optionally stage, apply, finalize, and advertise NMI/offline safety.
