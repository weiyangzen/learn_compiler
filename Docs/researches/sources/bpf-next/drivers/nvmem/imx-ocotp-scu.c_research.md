# Research: sources/bpf-next/drivers/nvmem/imx-ocotp-scu.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/imx-ocotp-scu.c`
Purpose: i.MX8 SCU-mediated OCOTP provider using SCFW RPC for reads and SIP SMC for writes.

Important symbols: region tables mark ECC and hole areas; `imx_sc_misc_otp_fuse_read()` performs RPC reads; `imx_scu_ocotp_read()` zero-fills holes; `imx_scu_ocotp_write()` only permits one 32-bit word at a time, rejects holes, and protects ECC words from being programmed twice.

Dependencies/integration: depends on `imx_scu_get_handle()`, SCU RPC ABI, ARM SMC, and DT match data. Registers a writable NVMEM named `imx-scu-ocotp`.

Risks/study notes: global `scu_ocotp_mutex` serializes all devices. `stride = 1` with `word_size = 4` means NVMEM core may allow byte-offset addressing for reads while writes enforce 4-byte transactions locally. Write return path passes through raw `res.a0` status.
