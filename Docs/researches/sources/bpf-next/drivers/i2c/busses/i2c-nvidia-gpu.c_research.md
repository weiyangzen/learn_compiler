# Research: sources/bpf-next/drivers/i2c/busses/i2c-nvidia-gpu.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-nvidia-gpu.c`
- Purpose: minimal PCI I2C master driver for NVIDIA GPU Type-C/UCSI support, mainly to host a Cypress CCGx UCSI child over a small on-GPU I2C engine.
- Key symbols/config: fixed 100 kHz bus setup in `gpu_enable_i2c_bus()`, status polling in `gpu_i2c_check_status()`, bytewise write path plus limited `gpu_i2c_read()` using a 32-bit data register, and quirks restricting reads to 4 bytes.
- Dependencies/integration/risk: depends on PCI, runtime PM, and `i2c_new_ccgx_ucsi()` from `i2c-ccgx-ucsi.h`; software node `ccgx_node` injects device properties. Main risk is hardware limitation around implicit STOP/read semantics, reflected in `.max_read_len = 4` and combined-transfer constraints; probing is intentionally broad by PCI class and may bind hardware that only fails later.
