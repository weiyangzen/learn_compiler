# Research: sources/bpf-next/drivers/net/ethernet/smsc/smsc911x.h

Source group: `group-002651-d283b964690e`
Grouped report: `Docs/researches/groups/group-002651-d283b964690e_research.md`

## `sources/bpf-next/drivers/net/ethernet/smsc/smsc911x.h`
- Purpose: local hardware header for the LAN911x/LAN921x family. It defines chip IDs, register offsets, bitfields, debug/logging macros, and a few integration hooks used by `smsc911x.c`.
- Important symbols/configuration: chip IDs (`LAN9115`…`LAN9250`, `LAN89218`), FIFO thresholds, `SMSC_NAPI_WEIGHT`, `USE_PHY_WORK_AROUND`, logging macros `SMSC_WARN`/`SMSC_TRACE`, lock assertion macro `SMSC_ASSERT_MAC_LOCK`, the full register map (`INT_STS`, `HW_CFG`, `PMT_CTRL`, `MAC_CSR_CMD`, `MII_ACC`, etc.), and hook macros `SMSC_INITIALIZE()` / `smsc_get_mac(dev)`.
- Dependencies: generic kernel headers for PHY register definitions via `<linux/smscphy.h>` and any arch override via `CONFIG_SMSC911X_ARCH_HOOKS`.
- Integration role: this header gives `smsc911x.c` its entire MMIO/CSR vocabulary and compile-time behavior switches. The hook macros allow architecture code to extend init or override MAC sourcing without editing the driver core.
- Risks: `USE_PHY_WORK_AROUND` is compile-time and pulls in an intrusive loopback/reset validation path during init. Debug behavior is also compile-time via `USE_DEBUG`, so diagnostics vary by build. Hook macros can alter behavior non-locally.
- Study notes: use it as a register map alongside `smsc911x.c`; nearly every magic constant in the driver resolves here.
