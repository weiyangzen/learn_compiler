# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_nvram.c

Source group: `group-003283-635b679413ef`
Grouped report: `Docs/researches/groups/group-003283-635b679413ef_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_nvram.c`
Purpose: reads adapter NVRAM / firmware configuration and applies it to host/target settings for the Symbios/Tekram driver family.

Important symbols/configuration:
- Setup functions: `sym_nvram_setup_host()` and `sym_nvram_setup_target()` map NVRAM fields into `sym_hcb`/`sym_tcb`.
- Vendor-specific decoders: `sym_Symbios_setup_target()`, `sym_Tekram_setup_target()`.
- EEPROM bit-banging for 24C16 (`S24C16_*`) over GPIO and 93C46 (`T93C46_*`) for Tekram devices.
- Validators: `sym_read_Symbios_nvram()` checks trailer, byte count, checksum; `sym_read_Tekram_nvram()` chooses EEPROM type by PCI device and verifies a 16-bit checksum.
- Top-level selectors: `sym_read_nvram()` and `sym_nvram_type()`.

Dependencies:
- `sym_glue.h`, `sym_nvram.h`, low-level register macros like `OUTB/INB`, `udelay()`.
- PCI device IDs and, conditionally, PA-RISC PDC firmware hooks.
- Structure/flag definitions from `sym_nvram.h`.

Integration role:
- Feeds persistent adapter policy into runtime fields such as host ID, sync period, bus width, queue tags, scan order, and bus reset avoidance.
- Encapsulates vendor-specific storage formats so the rest of the driver sees normalized `sym_nvram` data.

Risks:
- Hardware-facing GPIO toggling is timing-sensitive and depends on current controller GPIO register contents being restored correctly.
- `sym_write_S24C16_nvram()` appears to use loop variable `y` without a visible declaration in the provided snippet; that would be a build issue if write support is enabled.
- Tekram target parsing and checksum rules are vendor-specific and easy to misread.
- Eventual runtime behavior depends on silent defaults when reads or checksum validation fail.

Study notes:
- The read paths are more important than the setup helpers; they show how the driver autodetects multiple EEPROM protocols on shared GPIO hardware.
- The normalization boundary is `struct sym_nvram`: raw format parsing stays here, policy application happens via the setup functions.
