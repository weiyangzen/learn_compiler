# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x.h

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x.h`
- Purpose: primary ETMv4/ETE register/bitfield header plus driver state definitions. It maps the ETM memory/sysreg register space, abstracts access over MMIO vs system registers, and defines the in-memory configuration/save-state structures used by the ETMv4 driver.
- Important symbols: large register offset set (`TRC*`), feature bit masks from `TRCIDR*`/`TRCCONFIGR*`, resource-selector helpers `etm4_res_sel_single()` and `etm4_res_sel_pair()`, sysreg encoding helpers (`ETM4x_REG_NUM_TO_SYSREG`, `READ_ETM4x_REG`, `WRITE_ETM4x_REG`), unified read/write macros (`etm4x_read32/64`, `etm4x_write32/64`), architecture encodings (`ETM_ARCH_VERSION`, `ETM_DEVARCH_*`), and the main state carriers `struct etmv4_config`, `struct etmv4_save_state`, `struct etmv4_drvdata`.
- Dependencies: kernel bitfield/macrology (`BIT`, `GENMASK`, `FIELD_PREP`, `FIELD_FIT`), ARM sysreg accessors from `<asm/sysreg.h>`, IO barrier helpers (`__io_ar`, `__io_bw`), and CoreSight-private constants from `coresight-priv.h`.
- Integration role: this header is the contract shared by ETMv4 implementation files. It standardizes capability discovery, runtime configuration, suspend/resume save state, and per-device bookkeeping across ETMv4 and ETE implementations.
- Risks: extensive macro-generated register lists are easy to drift from architecture specs; `etm4x_sysreg_offset`’s constant/non-constant split means invalid offsets may fail only at runtime; `etm4_res_sel_pair(0)` is explicitly invalid/unpredictable and guarded only by build/runtime assertions.
- Study notes: pay attention to the two access models. `drvdata->base`/`io_mem` decides whether the same logical register is reached by MMIO or sysreg instructions, and several macros enumerate exactly which registers are legal on each path.
