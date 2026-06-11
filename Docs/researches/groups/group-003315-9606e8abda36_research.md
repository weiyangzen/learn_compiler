## `sources/bpf-next/drivers/ssb/pcihost_wrapper.c`
PCI-host wrapper that installs standard `probe`/`remove` hooks on an externally supplied `struct pci_driver` via exported `ssb_pcihost_register()`. `ssb_pcihost_probe()` allocates `struct ssb_bus`, enables the PCI function, requests BARs, disables RETRY_TIMEOUT in config dword `0x40`, then calls `ssb_bus_pcibus_register()`; PM sleep hooks suspend/resume the SSB bus around PCI save/disable/restore/enable. Main dependencies are Linux PCI/PM APIs plus core SSB bus helpers; study the manual config-register tweak and the wakeup-path propagation in suspend.

## `sources/bpf-next/drivers/ssb/pcmcia.c`
Implements the PCMCIA hostbus backend for SSB: config-space byte I/O helpers, core/segment switching, MMIO read/write ops in `ssb_pcmcia_ops`, SPROM read/write/sysfs plumbing, CIS tuple parsing for invariants, and host init/exit. Important state is cached in `bus->mapped_device` and `bus->mapped_pcmcia_seg`, synchronized with `bar_lock`; dependencies are PCMCIA CIS/config APIs, generic MMIO helpers, and shared SPROM/sysfs helpers. Risks visible here: `ssb_pcmcia_sprom_check_crc()` is a stub that always succeeds, and `ssb_pcmcia_block_read()` / `ssb_pcmcia_block_write()` compute `addr` before `select_core_and_segment()` may rewrite `offset`, so segment-switching/block-I/O deserves close study.

## `sources/bpf-next/drivers/ssb/scan.c`
Central SSB enumerator: names cores with `ssb_core_name()`, maps/reads bus windows per host type, derives fallback chip/core counts for older devices, and populates `bus->devices[]` plus singleton pointers like `bus->chipco.dev` and `bus->pcicore.dev`. It depends on host-specific switch/read helpers from PCI/PCMCIA/SDIO backends and on SSB register definitions from `ssb_regs.h`. Risks/study points: non-ChipCommon fallback identification is heuristic, extra 802.11 cores are dropped except for a short PCI-ID allowlist, and the PCMCIA scan path switches segments inline without checking those return codes.

## `sources/bpf-next/drivers/ssb/sdio.c`
SDIO hostbus backend analogous to `pcmcia.c`: programs the backplane window through `SBSDIO_FUNC1_SBADDR*`, exposes `ssb_sdio_ops`, supports enumeration helpers, and parses SDIO CIS tuples into `ssb_sprom` / `ssb_boardinfo`. It depends on MMC/SDIO host-claiming and transfer APIs, and uses `bus->sdio_sbaddr` as the core/window cache. Notable behavior is default-value-on-error reads, optional `SSB_QUIRK_SDIO_READ_AFTER_WRITE32`, and invariants parsing from the linked tuple list rather than explicit SPROM access.

## `sources/bpf-next/drivers/ssb/sprom.c`
Shared SPROM support: converts SPROM words to/from strict hex dumps, implements generic sysfs show/store handlers, freezes/thaws SSB devices around writes, and provides a single architecture-registered PCI fallback SPROM callback. Key entry points are `ssb_attr_sprom_show()`, `ssb_attr_sprom_store()`, `ssb_arch_register_fallback_sprom()`, `ssb_fill_sprom_with_fallback()`, and `ssb_is_sprom_available()`. Risks/study notes: the text format is exact-length and endian-swapped with `swab16()`, fallback SPROM is explicitly PCI-only, and SPROM availability on PCI is gated by ChipCommon revision/capability bits.

## `sources/bpf-next/drivers/ssb/ssb_private.h`
Internal SSB header collecting feature-gated declarations, inline no-op stubs when host support is disabled, shared helper prototypes, and `struct ssb_freeze_context`. It is the glue layer between host backends (`pci.c`, `pcmcia.c`, `sdio.c`), scan/SPROM logic, and core drivers. Main study point is the heavy `CONFIG_*` gating: callers may silently get stubbed success paths, so behavior depends strongly on build configuration.

## `sources/bpf-next/drivers/staging/Kconfig`
Top-level `STAGING` menu describing the support/quality contract for staging drivers and sourcing sub-Kconfig files such as `axis-fifo` and `fbtft`. Integration role is purely build-time configuration routing. Risk is organizational rather than code-level: only drivers listed here become user-selectable under `CONFIG_STAGING`.

## `sources/bpf-next/drivers/staging/Makefile`
Staging-directory build map: wires config symbols to subdirectories and always includes `media/` from this subtree. It integrates Kconfig selections into kbuild object recursion. Study notes: `axis-fifo/` is controlled by `CONFIG_XIL_AXIS_FIFO`, while many other staging trees are similarly opt-in.

## `sources/bpf-next/drivers/staging/axis-fifo/Kconfig`
Defines `CONFIG_XIL_AXIS_FIFO` as a tristate platform driver for the Xilinx AXI-Stream FIFO IP, gated by `OF && HAS_IOMEM`. It exposes the driver to device-tree based systems and documents the non-DMA Ethernet use case. No runtime logic; the important interface is the config symbol itself.

## `sources/bpf-next/drivers/staging/axis-fifo/Makefile`
Single-object kbuild file that builds `axis-fifo.o` when `CONFIG_XIL_AXIS_FIFO` is enabled. It is the minimal bridge between the Kconfig symbol and the implementation file. No further dependencies beyond kbuild.

## `sources/bpf-next/drivers/staging/axis-fifo/axis-fifo.c`
Misc-character-driver wrapper over the Xilinx AXI-Stream FIFO IP: maps registers, parses DT properties, resets/enables interrupts, exposes blocking/nonblocking `read`/`write`/`poll`, and wakes waitqueues from IRQ completion bits. Important symbols are the register offsets/masks, `struct axis_fifo`, `axis_fifo_parse_dt()`, and the miscdevice/debugfs plumbing; dependencies are platform/OF APIs, MMIO, IRQs, miscdevice, debugfs, and userspace copy helpers. Risks/study notes: packets must be 32-bit aligned and smaller than `tx_fifo_depth - 4`, DT requires both TX/RX widths to be exactly 32, and error recovery is reset-free except for explicit `reset_ip_core()` during probe.

## `sources/bpf-next/drivers/staging/fbtft/Kconfig`
Defines the `FB_TFT` staging menu plus a large set of per-controller tristates. Shared gating is `FB && SPI && BACKLIGHT_CLASS_DEVICE` with `FB_BACKLIGHT` and deferred sysmem helpers selected. The file is purely configuration, but it defines the driver surface area and which controller files in this subset are selectable.

## `sources/bpf-next/drivers/staging/fbtft/Makefile`
Builds the `fbtft` core (`fbtft-core.o`, `fbtft-sysfs.o`, `fbtft-bus.o`, `fbtft-io.o`) plus controller-specific modules keyed by `CONFIG_FB_TFT_*`. Integration role is straightforward kbuild assembly. Visible risk: `fb_ssd1325.o` is tied to `CONFIG_FB_TFT_SSD1305` instead of a dedicated `SSD1325` symbol, which looks like a build-selection mistake.

## `sources/bpf-next/drivers/staging/fbtft/fb_agm1264k-fl.c`
Specialized FBTFT driver for a dual-KS0108 monochrome panel: validates custom GPIO wiring, writes controller-select-prefixed commands, dithers RGB565 framebuffer data to 1bpp using a small diffusion matrix, then writes left/right halves separately. Important symbols are the GPIO aliases (`EPIN`, `RW`, `CS0`, `CS1`), `write_reg8_bus8()`, `write_vmem()`, and the gamma-correction table; it depends on the generic FBTFT core plus GPIO bit-banging. Study notes: `addr_win` is a file-global window cache, grayscale conversion is CPU-heavy, and this driver is much less generic than the MIPI-style controllers around it.

## `sources/bpf-next/drivers/staging/fbtft/fb_bd663474.c`
FBTFT panel driver for the BD663474 controller with a large hard-coded power/display init sequence and simple rotation-dependent address/window programming. Key hooks are `init_display()`, `set_addr_win()`, and `set_var()` with `regwidth = 16`, `WIDTH = 240`, `HEIGHT = 320`. Integration is conventional FBTFT; the main study area is the register script and how rotation maps onto GRAM coordinates.

## `sources/bpf-next/drivers/staging/fbtft/fb_hx8340bn.c`
Himax HX8340BN driver using 8-bit command registers, optional 9-bit SPI emulation context, MIPI DCS pixel/address mode commands, and programmable gamma curves. Important configuration includes `TXBUFLEN`, `DEFAULT_GAMMA`, and the `emulate` module parameter; dependencies are FBTFT plus `mipi_display.h`. Study notes: only gamma curve `GC0` is customized when curve selector is zero, so `set_gamma()` is partly a mode selector rather than pure LUT programming.

## `sources/bpf-next/drivers/staging/fbtft/fb_hx8347d.c`
HX8347D controller driver with explicit power/drive init script, address-window register writes, rotation via register `0x16`, and two 14-entry gamma curves with masking. It is a standard FBTFT integration with `regwidth = 8`. Risk/study point: `set_gamma()` intentionally becomes a no-op if every input entry is zero.

## `sources/bpf-next/drivers/staging/fbtft/fb_hx8353d.c`
HX8353D driver that initializes through extended command mode, sets an RGB LUT, and programs one 19-entry gamma curve directly into register `0xE0`. Core hooks are `init_display()`, `set_var()`, and `set_gamma()`; dependencies are FBTFT and MIPI DCS constants. Study note: display geometry is `128x160`, not obvious from controller family naming.

## `sources/bpf-next/drivers/staging/fbtft/fb_hx8357d.c`
HX8357D driver using symbolic command names from `fb_hx8357d.h`, with a long panel/gamma/power init sequence and orientation handling through `MIPI_DCS_SET_ADDRESS_MODE`. It depends on FBTFT, MIPI DCS, and the local header for controller-specific opcodes. The code is mostly initialization data; the main behavior to study is the `par->bgr` inversion logic in `set_var()`.

## `sources/bpf-next/drivers/staging/fbtft/fb_hx8357d.h`
Local command/constant header for HX8357B/D-family controllers, including opcode names and color constants. It is consumed by `fb_hx8357d.c` to keep register scripts readable. No logic, but it defines the ABI between that driver source and the controller datasheet.

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9163.c`
ILI9163 driver with an init sequence tailored to known 128x128 modules that really expose 128x160 controller memory, handled through `__OFFSET` in `set_addr_win()`. It uses MIPI DCS for sleep/pixel-format/address mode and optional compile-time gamma adjustment guarded by `GAMMA_ADJ`. Study notes: rotation logic is asymmetric because of the module wiring quirk, and `set_var()` will coerce unexpected rotation values back to `0`.

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9320.c`
ILI9320 driver that optionally reads a device code, then runs a large application-note register sequence and exposes rotation/gamma programming for a 16-bit register bus. Important functions are `read_devicecode()`, `init_display()`, `set_addr_win()`, `set_var()`, and `set_gamma()`. Risk/study point: unrecognized device IDs only emit a warning; the driver still proceeds with the fixed initialization script.

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9325.c`
ILI9325 driver similar to `fb_ili9320.c` but parameterized with module params (`bt`, `vc`, `vrh`, `vdv`, `vcm`) that tune power and VCOM voltages before the init sequence. It depends on FBTFT and kernel module-param infrastructure. Study notes: the comment block documents the electrical assumptions explicitly; the runtime masks those params down to controller field widths before programming.

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9340.c`
Compact ILI9340 driver with an Adafruit-derived init script and simple `set_var()` that maps rotation into `MADCTL` bits plus `par->bgr`. It is a conventional `regwidth = 8` FBTFT controller binding. Main study point is the hard-coded gamma/power sequence rather than any novel transport logic.

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9341.c`
ILI9341 driver with 9-bit-SPI-aware context, explicit startup script, `TXBUFLEN`, and two 15-entry gamma tables written to `0xE0/0xE1`. It uses `FBTFT_REGISTER_SPI_DRIVER`, so it binds through SPI vendor/device naming rather than only generic platform aliases. Study notes: the orientation logic uses the classic `MEM_X/Y/V/L/H` bitfields, matching many other MIPI-like panels in this tree.

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9481.c`
ILI9481 driver expressed mostly as a compact `default_init_sequence[]` interpreted by the core, with only rotation handled in code via `set_var()`. Dependencies are minimal: FBTFT plus MIPI DCS helpers. The interesting integration point is the sequence-table format (`-1` command, `-2` delay, `-3` end marker) used repeatedly in this subsystem.

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9486.c`
ILI9486 driver following the same sequence-table pattern, tailored to a “PiScreen” style configuration and exposing only rotation through `set_var()`. Important configuration is `WIDTH = 320`, `HEIGHT = 480`, `regwidth = 8`. Study note: the init sequence exits sleep twice, which is visible behavior worth checking against datasheet expectations.

## `sources/bpf-next/drivers/staging/fbtft/fb_pcd8544.c`
Monochrome Nokia-style PCD8544 driver that treats any nonzero RGB565 pixel as on, packs 84x48 pixels into 6 pages, and reuses the gamma sysfs interface to control LCD contrast. Core hooks are `init_display()`, `write_vmem()`, and `set_gamma()`; module params `tc` and `bs` tune temperature coefficient and bias. Integration is straightforward FBTFT with a 1-byte command bus and small fixed TX buffer.

## `sources/bpf-next/drivers/staging/fbtft/fb_ra8875.c`
RA8875 driver with its own SPI write routine, resolution-dependent timing init branches for 320x240 through 800x480, custom register-write framing (`0x80` for index, `0x00` for data), and a specialized 16bpp framebuffer writer. It depends on SPI/GPIO plus FBTFT and is more transport-custom than most files here. Risks/study notes: unsupported resolutions fail at runtime, and `set_addr_win()` uses `xs + xe` / `ys + ye`, so callers must understand whether `xe/ye` are end coordinates or extents in FBTFT core conventions.

## `sources/bpf-next/drivers/staging/fbtft/fb_s6d02a1.c`
S6D02A1 driver using a long sequence-table init and a small `set_var()` that maps rotation/BGR into `MADCTL`. It fits the common FBTFT pattern with `128x160` geometry and no custom framebuffer packing. Study note: most controller behavior is data-driven in `default_init_sequence[]`.

## `sources/bpf-next/drivers/staging/fbtft/fb_s6d1121.c`
Samsung S6D1121 driver with a full register-script init, rotation/window programming for a 16-bit register interface, and two 14-entry gamma curves. It is structurally close to the ILI932x family drivers, suggesting similar controller programming models. Main study point is the exact gamma register mapping, which is non-linear across `0x30`-`0x3D`.

## `sources/bpf-next/drivers/staging/fbtft/fb_seps525.c`
SEPS525 OLED driver with symbolic register definitions, an explicit init sequence, optional windowing guarded by `seps525_use_window`, and limited rotation support (`0` and `180` only). It depends on FBTFT and uses BGR swapping through the controller’s display-mode register. Risk/study point: `set_var()` rejects `90`/`270` with `-EINVAL`, so userspace rotation expectations differ from most other FBTFT drivers.

## `sources/bpf-next/drivers/staging/fbtft/fb_sh1106.c`
SH1106 OLED driver that validates resolution/rotation, programs page-based addressing, packs framebuffer bits per page in `write_vmem()`, and uses contrast as “gamma”. Important details are the fixed column offset of 2, custom `write_register()` that keeps DC low across all bytes, and `txbuflen = WIDTH`. Study note: unlike many peers, rotation is explicitly unsupported.

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1289.c`
SSD1289 driver with a classic hard-coded init sequence, rotation handling via register `0x11`, and two 10-entry gamma curves. It exposes a `reg11` module parameter and avoids touching register `11h` in `set_var()` unless the active init hook is the built-in `init_display()`. That guard is a notable integration detail if the core or board code swaps initialization behavior.

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1305.c`
SSD1305 OLED driver with page-based vertical addressing, framebuffer bit-packing, optional contrast defaulting from panel height, and blank/contrast hooks. It is similar in shape to the SSD1306 driver but includes rotation-aware segment/COM mapping in init and address setup. Study note: comments warn that command bytes must be sent one at a time because DC must stay low throughout.

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1306.c`
SSD1306 OLED driver for several small geometries, including special address-window handling for `64x48`, page-packed `write_vmem()`, and contrast-driven gamma. It depends on generic FBTFT write support plus GPIO DC control. Study note: the code explicitly calls out a datasheet-out-of-bounds VCOMH setting (`0x40`), which is useful context for hardware bring-up.

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1325.c`
SSD1325 grayscale OLED driver that converts RGB565 pixels to 4-bit grayscale nibbles, packs two pixels per byte, and uses the gamma interface as a grayscale lookup-table uploader. It depends on FBTFT and a custom `rgb565_to_g16()` helper. Risks/study notes: the grayscale LUT validator allows only small incremental values, and build selection appears to rely on the suspicious Makefile mapping noted earlier.

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1331.c`
SSD1331 OLED driver with command/data split writes via `write_reg8_bus8()`, grayscale LUT programming through a 63-entry accumulated gamma curve, and simple window/blank hooks. It is a standard FBTFT binding with `96x64` geometry. Study point: the gamma validator is cumulative and enforces the controller’s “sum <= 180” constraint rather than masking fields.

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1351.c`
SSD1351 OLED driver that can optionally register an onboard backlight device, runs a fixed init sequence, maps rotation into remap-register bits, and exposes another cumulative 63-entry grayscale gamma table. Dependencies include backlight core, SPI, and `string_choices.h` for debug logging. Integration note: backlight control is only installed when `pdata->display.backlight == FBTFT_ONBOARD_BACKLIGHT`.

## `sources/bpf-next/drivers/staging/fbtft/fb_st7735r.c`
ST7735R driver using a sequence-table init, two 16-entry gamma curves, and standard MIPI `MADCTL` rotation handling. It is representative of the simpler FBTFT color-panel drivers where most complexity is the initialization data. Study note: the default init explicitly exits invert mode before enabling display.

## `sources/bpf-next/drivers/staging/fbtft/fb_st7789v.c`
More advanced ST7789V driver with optional tearing-effect GPIO/IRQ synchronization, panel-specific init choices (`HSD20_IPS`), transport selection based on bus width, and masked gamma programming for positive/negative curves. It depends on completions, IRQs, GPIO descriptors, MIPI DCS, and generic FBTFT write helpers. Key risks/study points are TE-timeout handling, the compile-time `HSD20_IPS` specialization, and the fact that unsupported bus widths only log and return `0` in `write_vmem()`.

## `sources/bpf-next/drivers/staging/fbtft/fb_tinylcd.c`
Custom Tinylcd driver with a compact controller-specific init script and rotation implemented by changing both gate-scan (`0xB6`) and `MADCTL`. It is otherwise a simple FBTFT color-panel binding. Study note: it uses `fsleep(250)` after sleep exit, unlike most peers’ `mdelay/msleep`.

## `sources/bpf-next/drivers/staging/fbtft/fb_tls8204.c`
TLS8204 monochrome driver structurally similar to `fb_pcd8544.c`, with small command helpers, row-wise framebuffer packing, and gamma reused as contrast. It adds a `bs` module param for bias tuning and writes each row separately after repositioning the RAM pointer. Integration is pure FBTFT with `backlight = 1`.

## `sources/bpf-next/drivers/staging/fbtft/fb_uc1611.c`
UC1611 grayscale LCD driver for `240x160` that reconfigures SPI CS polarity, programs bias/temperature/pump settings from module params, maps rotation into controller RAM/LCD mapping bits, and packs 8bpp framebuffer data into 4-bit-on-panel transfers for bus widths 8 or 9. Dependencies include SPI reconfiguration, GPIO DC control, and FBTFT bus-width-aware write hooks. Risks/study notes: runtime behavior depends heavily on `pdata->display.buswidth`, and unsupported widths only log an error.

## `sources/bpf-next/drivers/staging/fbtft/fb_uc1701.c`
UC1701 monochrome driver with fixed initialization, per-page framebuffer packing, and minimal addressing support for a `102x64` panel. It depends on FBTFT plus GPIO DC toggling and does not expose gamma or rotation logic. Study note: command definitions are localized and readable, making this a good reference for page-addressed monochrome controllers.

## `sources/bpf-next/drivers/staging/fbtft/fb_upd161704.c`
uPD161704 driver with a long power/timing/window init script, 16-bit register bus, and simple rotation/window programming. It follows the same structural model as several other 240x320 TFT drivers in this tree. Main study point is the register script itself; there is little transport-specific customization beyond standard FBTFT hooks.

## `sources/bpf-next/drivers/staging/fbtft/fbtft-bus.c`
Core FBTFT transport helpers: macro-generated `write_reg` implementations for 8/16-bit buses, 9-bit SPI register writes, and generic framebuffer write helpers for 16bpp over 8/9/16-bit transports. Important symbols are `define_fbtft_write_reg(...)`, `fbtft_write_vmem16_bus8()`, `fbtft_write_vmem16_bus9()`, and `fbtft_write_vmem16_bus16()`. Study notes: this file is the common ABI layer many controller drivers rely on, and behavior around `par->startbyte`, endian conversion, and 9-bit emulation padding is central to understanding controller-specific code above.
