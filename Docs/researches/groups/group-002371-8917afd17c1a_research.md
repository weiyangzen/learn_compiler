## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/devlink.c`
- Purpose: implements DSA/devlink exposure for mv88e6xxx switches: runtime params, resource accounting, debug regions, and fixed info reporting.
- Important symbols: `mv88e6xxx_devlink_param_get/set()` gate the `ATU_hash` parameter through `chip->info->ops->{atu_get_hash,atu_set_hash}`; `mv88e6xxx_setup_devlink_resources()` registers `ATU` plus four per-bin child resources with occupancy callbacks backed by `mv88e6xxx_g2_atu_stats_*()` and `mv88e6xxx_g1_atu_get_next()`.
- Integration: all register-facing paths take `mv88e6xxx_reg_lock()`, convert `dsa_switch`/`devlink` objects back to `mv88e6xxx_chip`, and depend on Global1/Global2 helpers plus chip capability predicates like `mv88e6xxx_has_stu()` and `mv88e6xxx_has_pvt()`.
- Risks and study notes: debug snapshots copy raw register state verbatim into allocated buffers and intentionally defer decoding to userspace; region sizes for ATU/VTU/STU are computed from chip limits, but `mv88e6xxx_region_atu_snapshot()` allocates by `mv88e6xxx_num_databases(chip)` while iterating potentially many entries per FID, so capacity assumptions deserve scrutiny.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/devlink.h`
- Purpose: public header for the driver’s devlink integration points.
- Important symbols: setup/teardown entry points for params and regions, param get/set hooks used by DSA devlink plumbing, and `mv88e6xxx_devlink_info_get()` for `devlink info`.
- Integration: this is the narrow interface consumed by the rest of the mv88e6xxx driver; implementation details remain private to `devlink.c`.
- Risks and study notes: no capability macros or stubs here, so callers must arrange that the corresponding devlink features are valid for the current chip.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1.c`
- Purpose: provides generic Global1 register accessors and common control flows for reset, PPU state, EEPROM completion, MAC programming, priority maps, monitor/cpu port routing, RMU disable, and statistics.
- Important symbols: `mv88e6xxx_g1_read/write/wait_*()` are the base primitives; reset/PPU helpers are chipset-specific (`mv88e6185_*`, `mv88e6250_*`, `mv88e6352_*`); `mv88e6xxx_g1_stats_snapshot/read/clear()` drive the stats state machine through `MV88E6XXX_G1_STATS_OP`.
- Integration: almost every higher-level block in this subset depends on these helpers, especially devlink snapshots, ATU/VTU logic, PHY/PPU coordination, and monitoring features.
- Risks and study notes: many operations assume exact hardware bit semantics and completion polling; `mv88e6xxx_g1_is_eeprom_done()` relies on a read-clear interrupt bit and treats `0xffff` specially, so sequencing around resets matters.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1.h`
- Purpose: register map and function declarations for Global1.
- Important symbols: dense macro set for status, control, VTU/STU, ATU, monitor, control2, and statistics registers; function prototypes cover both low-level access and higher-level ATU/VTU/STU operations.
- Integration: acts as the ABI between Global1 implementation files and consumers like devlink, hwtstamp, and interrupt handlers.
- Risks and study notes: this header encodes chipset-family variation mostly through macro names and multiple function variants, so understanding which op table picks which helper is essential when tracing behavior.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1_atu.c`
- Purpose: implements Address Translation Unit control: aging, hash mode, FID encoding/decoding, MAC/data register marshaling, get-next/load/purge/flush/move, and ATU violation IRQ handling.
- Important symbols: `mv88e6xxx_g1_atu_op()` hides the awkward FID field placement that changes with database count; `mv88e6xxx_g1_atu_getnext()` iterates using the current MAC cursor; `mv88e6xxx_g1_atu_prob_irq_thread_fn()` decodes violation state and updates per-port counters/traces.
- Integration: called from devlink region/resource code, switchdev/MAB handling, and IRQ setup paths; it depends on `chip->info` fields like `age_time_coeff` and `atu_move_port_mask`.
- Risks and study notes: move/remove support is capability-gated and returns `-EOPNOTSUPP` when the mask is absent; violation handling assumes `entry.state` carries `spid`, and miss handling conditionally calls `mv88e6xxx_handle_miss_violation()` only for non-standalone FIDs.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1_vtu.c`
- Purpose: implements VLAN Translation Unit and Spanning Tree Unit read/write/iterate/flush logic plus VTU violation IRQ handling.
- Important symbols: `mv88e6xxx_g1_vtu_vid_*`, `*_fid_*`, and `*_sid_*` marshal split VTU metadata; `mv88e6185_g1_vtu_data_*()` versus `mv88e6390_g1_vtu_data_*()` capture the major layout difference; `mv88e6xxx_g1_stu_getnext()` and `*_stu_loadpurge()` reuse the VTU op engine.
- Integration: used by higher-level VLAN/STP management and by devlink debug region snapshots; `mv88e6xxx_g1_vtu_flush()` also clears `chip->fid_bitmap`, tying VTU state to ATU/devlink enumeration.
- Risks and study notes: the code mixes common VTU op flow with chipset-specific packing, so wrong helper selection would silently corrupt membership/state data; IRQ handling only reports SPID/VID and does not snapshot full VTU contents.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2.c`
- Purpose: provides Global2 register access plus substantial functionality: reserved multicast-to-CPU control, trunk/device mapping, ingress rate limiting commands, PVT access, switch MAC programming, ATU stats, EEPROM I/O, internal/external SMI PHY access, watchdog handling, and a nested IRQ domain.
- Important symbols: `mv88e6xxx_g2_pvt_read/write()`, `mv88e6xxx_g2_{get,set}_eeprom{8,16}()`, and `mv88e6xxx_g2_smi_phy_{read,write}_{c22,c45}()` are major reusable helpers; `mv88e6xxx_g2_irq_setup()` builds a 16-line irqdomain hanging off Global1’s device interrupt; watchdog ops are delegated through `chip->info->ops->watchdog_ops`.
- Integration: this file is the backbone for EEPROM/MDIO/PTP-adjacent access, devlink ATU occupancy accounting, PCS/PHY support, and interrupt plumbing.
- Risks and study notes: many interfaces require strict busy-bit sequencing; the 16-bit EEPROM helpers do partial-word read-modify-write for odd offsets and enforce `WRITE_EN`, while watchdog recovery for 6390 can trigger a chip reset from IRQ context via the chip ops.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2.h`
- Purpose: register map and exported interface for Global2 features.
- Important symbols: macros describe interrupt bits, management controls, trunk/PVT/EEPROM/AVB/SMI/Watchdog/Misc layouts; prototypes expose the reusable helpers and declare chip-family-specific watchdog, AVB, and GPIO op tables.
- Integration: shared by Global2 implementation, AVB/PTP support, LEDs, PCS code, and devlink.
- Risks and study notes: this header is a key reference for lane/register ABI differences between 6352/6390/6393x families; many users rely on empty-mask conventions such as “MODE_45 is 0”.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2_avb.c`
- Purpose: wraps the Global2 AVB/PTP/TAI indirect register interface and publishes per-family `mv88e6xxx_avb_ops`.
- Important symbols: `mv88e6xxx_g2_avb_read()` supports up to four contiguous words per hardware snapshot; `mv88e6352_*` and `mv88e6390_*` variants differ in op encoding and special global port numbers.
- Integration: `hwtstamp.c` dispatches all low-level PTP register access through `chip->info->ops->avb_ops`, so these ops are the transport layer for timestamp hardware.
- Risks and study notes: callers must respect the read length limit and family-specific op encoding; this file only does register transport, not semantic decoding.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2_scratch.c`
- Purpose: implements access to scratch/misc indirect registers, GPIO control helpers, external-SMI muxing, and serdes strap inspection.
- Important symbols: `mv88e6xxx_g2_scratch_read/write()` form the indirect access primitive; `mv88e6352_gpio_ops` exposes GPIO get/set data/dir/pctl; `mv88e6390_g2_scratch_gpio_set_smi()` and `mv88e6393x_g2_scratch_gpio_set_smi()` handle family-specific mux semantics.
- Integration: PCS init for 6352 uses `mv88e6352_g2_scratch_port_has_serdes()`; external SMI configuration and GPIO consumers depend on the exported ops.
- Risks and study notes: the 6390 SMI mux path contains strap-dependent inversion via `NO_CPU`; `mv88e6352_g2_scratch_gpio_set_pctl()` appears to use `(func & mask) << offset`, which is worth double-checking because `mask` already includes the shift.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/hwtstamp.c`
- Purpose: implements hardware timestamp configuration and runtime RX/TX timestamp delivery for PTP frames.
- Important symbols: `mv88e6xxx_set_hwtstamp_config()` coordinates per-port enable/disable with global refcounted PTP enable; `mv88e6xxx_port_rxtstamp()` queues candidate RX skbs; `mv88e6xxx_txtstamp_work()` polls departure status and completes TX timestamps; `mv88e6xxx_hwtstamp_setup()` performs global switch-side PTP initialization.
- Integration: relies on `chip->info->ops->ptp_ops` for policy and register addresses, on AVB ops for register transport, and on the kernel PTP worker/timecounter infrastructure for deferred completion and timestamp conversion.
- Risks and study notes: TX supports only one in-flight timestamped skb per port (`MV88E6XXX_HWTSTAMP_TX_IN_PROGRESS`); RX logic drains queued frames around a single hardware timestamp slot, so unmatched queued packets are still delivered but lose hardware timestamps.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/hwtstamp.h`
- Purpose: register definitions and public API for mv88e6xxx PTP/hardware timestamp support.
- Important symbols: global and per-port PTP register macros, timestamp status bits, and the `#ifdef CONFIG_NET_DSA_MV88E6XXX_PTP` split between real declarations and `-EOPNOTSUPP`/no-op stubs.
- Integration: consumed by `hwtstamp.c` and by other driver code that conditionally exposes timestamping.
- Risks and study notes: the stubbed-out branch means callers can be unconditional at compile time; the status macros document only raw hardware fields, not higher-level policy.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/leds.c`
- Purpose: exposes per-port LEDs through the Linux LED class, supporting forced on/off, hardware blinking, and limited `netdev` hardware triggers.
- Important symbols: `mv88e6xxx_port_led_read/write()` drive the indirect port LED control register; `mv88e6352_led_hwconfigs[]` is the main policy table mapping ports/LED index/rules/fiber/blink to selector values; `mv88e6xxx_port_setup_leds()` binds firmware child nodes to `led_classdev`s.
- Integration: depends on port register access, per-port firmware nodes, DSA user ports for trigger device association, and the LED core’s hw-control API.
- Risks and study notes: selector support is explicitly table-driven for 6352-style hardware only; unsupported blink periods fall back with `-EINVAL`, and trigger decoding ignores special properties like fiber/blink when mapping selector back to rules.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/pcs-6185.c`
- Purpose: implements a minimal phylink PCS wrapper for 6185-family fixed serdes ports.
- Important symbols: `struct mv88e6185_pcs` stores one `phylink_pcs`, optional IRQ, and port identity; `mv88e6185_pcs_get_state()` derives link/duplex/speed directly from `MV88E6XXX_PORT_STS`; `mv88e6185_pcs_init()` instantiates the PCS only for specific static `cmode` values.
- Integration: connects serdes IRQ mapping to `phylink_pcs_change()` and stores the resulting PCS in `chip->ports[port].pcs_private`.
- Risks and study notes: `pcs_config()` and `pcs_an_restart()` are no-ops, so this is effectively a status-reporting PCS rather than a configurable serdes controller.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/pcs-6352.c`
- Purpose: implements Clause 22 Marvell serdes PCS support for 6352-family devices using a synthetic `mdio_device` and phylink PCS ops.
- Important symbols: the shared `marvell_c22_pcs` helpers switch to the fiber page, power the PCS, program advertisement/BMCR, handle IRQs, and decode link state through standard C22 registers; `mv88e6352_pcs_link_check()` filters auto-media cases by checking current `cmode`.
- Integration: uses the default MDIO bus plus serdes IRQ mapping; `mv88e6352_pcs_init()` is gated by `mv88e6352_g2_scratch_port_has_serdes()`.
- Risks and study notes: page switching is mutex-protected but error paths must restore the old page correctly; the PCS object is per-port even though it talks to the fixed `MV88E6352_ADDR_SERDES` address.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/pcs-639x.c`
- Purpose: implements richer Clause 45 PCS support for 6390/6393x families, covering both SGMII-like and 10G/XG/USXGMII modes plus multiple hardware errata workarounds.
- Important symbols: `struct mv88e639x_pcs` holds two `phylink_pcs` instances (`sgmii_pcs`, `xg_pcs`), one mdio endpoint, IRQ state, and errata flags; `mv88e639x_pcs_select()` chooses PCS by interface mode; family-specific pre/post-config hooks apply errata `3.14`, `4.6`, `4.8`, `5.2`, and the 2500BASE-X in-band AN workaround.
- Integration: depends on serdes lane mapping, default MDIO bus, phylink PCS callbacks, and vendor-specific C45 register definitions from other headers.
- Risks and study notes: power sequencing is mode-sensitive, especially on 6393x where the lane must be powered down during CMODE changes; `handle_irq` is switched dynamically to the active PCS flavor, so wrong mode selection could mis-handle interrupts.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/phy.c`
- Purpose: provides generic PHY register access, page switching helpers, and PPU disable/reenable coordination for chips where direct PHY access must temporarily stop the polling unit.
- Important symbols: `mv88e6xxx_phy_{read,write,_c45}` dispatch through chip ops and the default MDIO bus; `mv88e6xxx_phy_page_{read,write}` manage register 22 paging; `mv88e6xxx_phy_ppu_access_get/put()` serialize temporary PPU disable with a timer/workqueue-based delayed re-enable.
- Integration: chip-specific PHY ops are selected from `chip->info->ops`; setup/init/destroy wire the PPU state machine into driver lifecycle.
- Risks and study notes: PHY page writes restore page 0 afterward, so callers must not assume page persistence; the delayed PPU re-enable logic is intentionally “ugly” and race-aware, using `mutex_trylock()` in workqueue context.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/phy.h`
- Purpose: public header for PHY/PPU access helpers.
- Important symbols: page register constants, chip-specific PHY access prototypes, generic read/write/page APIs, and lifecycle hooks `mv88e6xxx_phy_init/destroy/setup`.
- Integration: consumed by the rest of the driver wherever direct PHY or paged register access is needed.
- Risks and study notes: the interface is deliberately thin; capability checks happen in `phy.c`, so callers should expect `-EOPNOTSUPP` for unsupported buses or operations.
