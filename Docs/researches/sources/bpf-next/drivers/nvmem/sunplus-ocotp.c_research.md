# Research: sources/bpf-next/drivers/nvmem/sunplus-ocotp.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/sunplus-ocotp.c`
Sunplus SP7021 OCOTP reader that drives OTPRX control registers for each byte read, then fetches the selected word from the `hb_gpio` window. `sp_otp_read_real()` computes bank/word/byte selection, triggers `OTP_READ`, polls `OTP_READ_DONE`, and extracts the desired byte; probe maps named resources `"hb_gpio"` and `"otprx"`, prepares the clock once, and registers a read-only byte-addressable NVMEM device. Risks/study notes: match data `sp_otp_v0` is currently unused, global static `sp_ocotp_nvmem_config` is probe-mutated, and the clock is prepared at probe but only unprepared on probe failure in the visible code.
