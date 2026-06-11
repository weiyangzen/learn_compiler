# Research: sources/bpf-next/drivers/fsi/fsi-master-ast-cf.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/fsi-master-ast-cf.c`
- Purpose: FSI master implemented by an Aspeed ColdFire coprocessor running downloaded firmware and arbitrating GPIO ownership with the host.
- Important symbols: `fsi_master_acf` stores GPIO metadata, reserved firmware memory, SRAM pool, optional CVIC, timing, and cached last address. Command construction mirrors protocol encodings (`build_ar_command`, `build_dpoll_command`, `build_epoll_command`, `build_term_command`); copro interaction centers on SRAM `CMD_STAT_REG` plus firmware layout from `cf-fsi-fw.h`.
- Dependencies/integration: reserved memory for firmware image, SCU regmap for ColdFire maps/reset, SRAM gen_pool, Aspeed GPIO copro hooks, optional CVIC SW interrupt, firmware loading via `request_firmware("cf-fsi-fw.bin")`, and FSI core master registration.
- Risks: this is the most complex FSI master here. It spans firmware ABI, GPIO ownership arbitration, external-mode switching, SRAM doorbell protocol, and response retry logic. Any mismatch in SRAM layout, reserved-memory alignment, or GPIO copro ownership can break the bus.
- Study notes: conceptually it parallels `fsi-master-gpio.c` at the protocol level, but offloads bit-banging to firmware. The `last_addr`/relative-address optimization and D_POLL/E_POLL retry flows are worth comparing directly with the GPIO master.
