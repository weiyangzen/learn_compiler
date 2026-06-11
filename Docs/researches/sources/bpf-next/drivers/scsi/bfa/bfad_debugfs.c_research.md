# Research: sources/bpf-next/drivers/scsi/bfa/bfad_debugfs.c

Source group: `group-003188-5bf10cce78ed`
Grouped report: `Docs/researches/groups/group-003188-5bf10cce78ed_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfad_debugfs.c`
Purpose: provides debugfs files for per-adapter trace dumps and direct register access.

Important symbols/configuration: supported files are declared in `bfad_debugfs_files[]`: `drvtrc`, `fwtrc`, `fwsave`, `regrd`, and `regwr`. `bfad_debugfs_init()` creates `/sys/kernel/debug/bfa/pci_dev:<pci_name>/...`; `bfad_debugfs_exit()` tears it down. `bfad_reg_offset_check()` enforces address-range rules before register reads/writes. `bfa_debugfs_enable` gates feature creation.

Dependencies: depends on debugfs, vmalloc, PCI BAR access, and the driver lock. Trace collection uses lower helpers `bfa_ioc_debug_fwtrc()` and `bfa_ioc_debug_fwsave()`. Register access uses `bfa_ioc_bar0()`, `readl()`, and `writel()`.

Integration role: this is a low-level operator/developer interface outside sysfs/BSG. It exposes in-memory trace modules directly and lets privileged users inspect or mutate chip registers for diagnosis.

Risks: `regwr` is raw MMIO mutation exposed through debugfs, so misuse can destabilize hardware/driver state. `regrd` stores a transient buffer in `bfad->regdata`; that state is shared at adapter scope, not per-open reader. Parsing uses `sscanf()` on user-provided `addr:len` or `addr:val` strings and relies on range masking/checking for safety. The root dentry and port-count handling are global and simple; lifetime issues would matter if multiple adapters churn quickly.

Study notes: the file separates open-time snapshot producers (`fwtrc`, `fwsave`) from streaming readers (`simple_read_from_buffer`). Address validation logic is specific to Crossbow/Catapult register space layout and worth reading with `bfa_ioc_devid()` semantics in mind.
