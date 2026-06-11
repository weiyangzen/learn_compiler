# Research: sources/bpf-next/drivers/i2c/busses/i2c-davinci.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-davinci.c`
- Purpose: TI DaVinci/Keystone I2C master driver with interrupt-driven transfers, runtime PM, optional GPIO-based bus recovery, and cpufreq-aware clock reprogramming.
- Important symbols/configuration: `struct davinci_i2c_dev` holds MMIO base, completion, PM/clock state, buffer pointers, and optional `has_pfunc`; `i2c_davinci_calc_clk_dividers()` derives PSC/CLKH/CLKL from input clock and target `clock-frequency`; `ti,has-pfunc` enables register-level GPIO bus recovery.
- Dependencies: uses clk, PM runtime, cpufreq notifiers, I2C recovery core, and platform firmware properties.
- Integration role: `i2c_davinci_xfer()` resumes the device, waits for bus idle, sends each message through `i2c_davinci_xfer_msg()`, and completes via `i2c_davinci_isr()`.
- Risks: transfer correctness depends on ISR/completion interaction and `buf_len` reaching zero; zero-length messages force repeat mode; recovery assumes controller GPIO mode exists when `has_pfunc` is set; suspend/resume is minimal and mostly reset-bit based.
