## `sources/bpf-next/drivers/net/ethernet/intel/e1000/e1000_main.c`
**Purpose:** Main Linux driver implementation for legacy `e1000` devices. It owns PCI registration, probe/remove, netdev lifecycle, ring allocation, TX/RX fast paths, interrupt/NAPI handling, VLAN/WoL/power management, and PCI error recovery.

**Important symbols/configuration:**
- `e1000_pci_tbl`, `e1000_driver`, `e1000_netdev_ops`: bind supported PCI IDs to Linux PCI/netdev hooks.
- Module params: `copybreak` controls small-packet copy-on-receive; `debug` seeds `msg_enable`.
- Lifecycle: `e1000_probe`, `e1000_remove`, `e1000_open`, `e1000_close`, `e1000_up`, `e1000_down`, `e1000_reset`.
- Ring/resource setup: `e1000_setup_*_resources`, `e1000_free_*_resources`, `e1000_alloc_queues`.
- RX/TX configuration: `e1000_configure_tx`, `e1000_setup_rctl`, `e1000_configure_rx`.
- Runtime paths: `e1000_intr`, `e1000_clean`, `e1000_clean_tx_irq`, `e1000_clean_rx_irq`, `e1000_clean_jumbo_rx_irq`, `e1000_xmit_frame`.
- Feature control: `e1000_fix_features`, `e1000_set_features`, VLAN helpers, MTU change logic, watchdog/reset work.
- PM / resilience: `e1000_suspend`, `e1000_resume`, `e1000_shutdown`, PCI AER callbacks.

**Dependencies:** Heavy use of Linux PCI, DMA, NAPI, workqueues, skb APIs, VLAN helpers, and hardware access/mac/phy helpers declared in `e1000.h`. Register access is abstracted through `er32`/`ew32` and related macros.

**Integration role:** This is the OS-facing glue layer that turns shared hardware logic into a usable Linux NIC driver. It wires adapter state to PCI core, net stack, DMA rings, and deferred work.

**Risks:**
- Extensive chip-specific errata handling: 64 KiB boundary rules, 82544 PCI-X alignment quirks, 82547 FIFO stall workaround, 82542 reset sequencing.
- Concurrency is delicate: reset flags, NAPI, interrupt masking, watchdog/reset work, and shutdown/remove paths interact tightly.
- RX/TX accounting and descriptor ownership depend on correct memory ordering (`dma_rmb`, `dma_wmb`, `smp_*` barriers).
- MTU changes swap RX allocator behavior dynamically; mistakes here can break ring refill or fragment handling.
- Error paths in `probe` and resource setup are nontrivial and worth tracing carefully.

**Study notes:**
- Read in order: `probe` -> `open` -> `configure/reset` -> `intr/NAPI` -> `clean_tx/clean_rx` -> `close/remove`.
- Watch how `adapter->clean_rx` and `adapter->alloc_rx_buf` are assigned based on MTU.
- The file mixes generic driver flow with silicon workarounds; separating those mentally helps.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000/e1000_osdep.h`
**Purpose:** OS-dependence shim for the legacy `e1000` code. It provides Linux MMIO/PIO register access macros and flash access helpers used by the shared hardware layer.

**Important symbols/configuration:**
- `er32`, `ew32`: core register read/write macros that switch between `E1000_*` and `E1000_82542_*` offsets based on `hw->mac_type`.
- `E1000_WRITE_REG_ARRAY*`, `E1000_READ_REG_ARRAY*`: indexed dword/word/byte register accessors.
- `E1000_WRITE_FLUSH()`: forces posted writes out by reading `STATUS`.
- Flash/config helpers: `GBE_CONFIG_*`, `E1000_WRITE_ICH_FLASH_REG*`, `E1000_READ_ICH_FLASH_REG*`.

**Dependencies:** Depends on `asm/io.h`, `phys_to_virt`, and register offset macros/types defined elsewhere (`e1000.h`-side headers).

**Integration role:** Small but central portability layer: every MMIO access in driver/shared code flows through these macros.

**Risks:**
- Macros assume an in-scope `hw` variable for `er32`/`ew32`; easy to misuse outside expected calling patterns.
- Offset selection for pre-82543 vs later MACs is encoded here, so mistakes ripple across the whole driver.
- `GBE_CONFIG_BASE_VIRT` uses direct physical-to-virtual conversion, which is architecture/platform-sensitive.

**Study notes:**
- Keep this header in mind when reading register accesses in `.c` files; it explains why the same source supports multiple MAC generations.
- `E1000_WRITE_FLUSH()` is part of correctness, not just style.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000/e1000_param.c`
**Purpose:** Module parameter definition and validation for the legacy `e1000` driver. It translates per-board arrays of integers into sanitized adapter settings.

**Important symbols/configuration:**
- `E1000_PARAM(...)` macro defines per-NIC module parameter arrays such as `TxDescriptors`, `RxDescriptors`, `Speed`, `Duplex`, `AutoNeg`, `FlowControl`, interrupt delay settings, `InterruptThrottleRate`, and `SmartPowerDownEnable`.
- `struct e1000_option` plus `e1000_validate_option()` implement shared validation for enable/range/list options.
- `e1000_check_options()` applies validated settings into `adapter`, ring counts, and `hw` fields.
- Media-specific validation lives in `e1000_check_fiber_options()` and `e1000_check_copper_options()`.

**Dependencies:** Uses `e1000.h` types/constants and driver logging helpers. It mutates `adapter->tx_ring`, `adapter->rx_ring`, `adapter->hw`, and interrupt tuning fields consumed later by `e1000_main.c`.

**Integration role:** Early software configuration stage called from probe. It determines descriptor counts, checksum behavior, link policy, autoneg advertisement, interrupt moderation, and PHY power policy before runtime bring-up.

**Risks:**
- Parameter semantics are stateful and interdependent, especially `Speed`/`Duplex`/`AutoNeg`/MDI-X validation.
- `InterruptThrottleRate` overloads special values `1`, `3`, and `4` into dynamic modes while rewriting `adapter->itr`.
- Descriptor counts are aligned to required multiples after validation; consumers must expect post-adjusted values rather than raw user input.
- Fiber/copper handling differs sharply; invalid combinations are silently coerced to defaults or ignored.

**Study notes:**
- This file explains many runtime defaults seen later in `e1000_main.c`.
- Trace which fields are copied directly to hardware state versus deferred until reset/link setup.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/80003es2lan.c`
**Purpose:** Device-family support code for the `e1000e` driver’s 80003ES2LAN controller variants. It installs MAC/PHY/NVM operation tables and implements ESB2-specific link, reset, semaphore, Kumeran, and PHY behavior.

**Important symbols/configuration:**
- Variant bring-up: `e1000_get_variants_80003es2lan()`, `e1000_init_mac_params_80003es2lan()`, `e1000_init_nvm_params_80003es2lan()`, `e1000_init_phy_params_80003es2lan()`.
- SW/FW arbitration: `e1000_acquire_swfw_sync_80003es2lan()` and release wrapper functions for PHY, MAC CSR, and NVM.
- GG82563 PHY access: paged read/write helpers `e1000_read_phy_reg_gg82563_80003es2lan()` / `...write...()`, including MDIC workaround timing.
- Link/reset/init: `e1000_setup_copper_link_80003es2lan()`, `e1000_cfg_on_link_up_80003es2lan()`, `e1000_reset_hw_80003es2lan()`, `e1000_init_hw_80003es2lan()`.
- Kumeran tuning: `e1000_read_kmrn_reg_80003es2lan()`, `e1000_write_kmrn_reg_80003es2lan()`, plus 10/100 vs 1000 config helpers.
- Exposed ops tables: `es2_mac_ops`, `es2_phy_ops`, `es2_nvm_ops`, and final `e1000_es2_info`.

**Dependencies:** Relies on `e1000e` shared helpers (`e1000e_*`, `e1e_rphy`, `e1e_wphy`), register macros (`er32`, `ew32`), PCI function/device identity, and ES2-specific constants from `80003es2lan.h`.

**Integration role:** This is the per-silicon specialization layer plugged into generic `e1000e` adapter logic via `struct e1000_info` and ops tables.

**Risks:**
- Semaphore handling is critical; missed release or timeout on `SW_FW_SYNC` can block PHY/NVM access across functions/firmware.
- PHY register paging is subtle; wrong page selection or MDIC workaround handling would corrupt reads/writes.
- Reset/init paths depend on ordering around PCIe master disable, PHY lock acquisition, Kumeran writes, and auto-read completion.
- Several errata/workaround paths are encoded as magic register changes; they are easy to disturb during refactors.

**Study notes:**
- Start from `e1000_es2_info`, then inspect which ops are overridden from generic `e1000e`.
- The file is mostly “policy and quirks,” not packet path logic.
- Kumeran and GG82563 PHY access are the main device-specific concepts to understand.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/80003es2lan.h`
**Purpose:** Constant definitions for the `e1000e` 80003ES2LAN support file, mainly Kumeran and GG82563 PHY register bits/defaults.

**Important symbols/configuration:**
- Kumeran offsets and control bits: `E1000_KMRNCTRLSTA_OFFSET_*`, FIFO bypass, in-band padding disable, half-duplex defaults, opmode flags.
- TX/RX timing defaults: `DEFAULT_TCTL_EXT_GCEX_80003ES2LAN`, `DEFAULT_TIPG_IPGT_*`.
- GG82563 PHY fields: crossover mode, polarity reversal, reverse autoneg, TX clock selection, cable length encoding, false-carrier behavior, electrical idle, in-band padding disable.
- Retry/tuning constants: `GG82563_MAX_KMRN_RETRY`.

**Dependencies:** Consumed directly by `80003es2lan.c`; meanings depend on surrounding `e1000e` register/PHY definitions from broader headers.

**Integration role:** Encodes device-specific register ABI for the ES2LAN support module.

**Risks:**
- These values are effectively hardware ABI. Incorrect edits would silently misprogram link, Kumeran, or PHY behavior.
- Several defines are used in workaround code rather than obvious feature code, so their operational impact is disproportionate.

**Study notes:**
- Best read side-by-side with `80003es2lan.c`; standalone semantics are limited.
- The header cleanly separates ES2LAN-specific bit encodings from the control flow that applies them.
