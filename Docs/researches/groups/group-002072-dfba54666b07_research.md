## `sources/bpf-next/drivers/mailbox/mailbox-sti.c`
- Purpose: STMicroelectronics STi mailbox controller driver implementing the Linux mailbox controller API for up to 4 hardware instances and a capped 20 logical channels.
- Important symbols/config: `sti_mbox_device` stores MMIO base, controller pointer, per-instance enabled bitmaps, and a spinlock; `sti_mbox_pdata` comes from OF match data (`st,stih407-mailbox` => 4 instances, 32 channels each); register offsets split IRQ status/set/clear and enable status/set/clear.
- Core flow: `sti_mbox_xlate()` allocates per-request `sti_channel` metadata into the first free framework slot; `startup` clears IRQ and enables the channel; `send_data` only pulses the IRQ-set register; RX IRQ top-half disables enabled channels and wakes the thread, thread callback emits `mbox_chan_received_data()`, clears IRQ, then re-enables the channel.
- Dependencies/integration: relies on the generic framework in `mailbox.c`, DT `mboxes` translation, and optional platform IRQ; without IRQ the probe registers a TX-only mailbox and uses framework polling via `last_tx_done`.
- Risks/study notes: `MBOX_BASE(mdev, inst)` advances by `inst * 4`, so instance windows are assumed to be tightly interleaved rather than large per-instance blocks; `STI_MBOX_CHAN_MAX` is a framework allocation cap, not hardware capacity; `shutdown` nulls `chan->con_priv`, so future xlate requests can reuse the slot.

## `sources/bpf-next/drivers/mailbox/mailbox-test.c`
- Purpose: generic mailbox test client exposing debugfs `message` and `signal` files to exercise mailbox TX/RX paths, optionally with MMIO-backed payload buffers.
- Important symbols/config: `mbox_test_device` holds TX/RX channels, optional `tx_mmio`/`rx_mmio`, a receive buffer, waitqueue, async notification state, and debugfs root; max sizes are `MBOX_MAX_SIG_LEN=8` and `MBOX_MAX_MSG_LEN=128`.
- Core flow: writing `signal` caches a sideband trigger buffer; writing `message` copies user data, selects either `signal` or full message as mailbox payload, and calls `mbox_send_message()`; `tx_prepare` pushes the message into `tx_mmio` when present; `rx_callback` copies from `rx_mmio` or API payload into `rx_buffer`, wakes blocking readers, and sends `SIGIO`.
- Dependencies/integration: client channels are acquired by name (`tx`/`rx`) through the mailbox framework; debugfs read path uses waitqueue + `poll` + `fasync`; intended as a validation harness for controller drivers.
- Risks/study notes: `message_write` frees `signal` and `message` immediately after `mbox_send_message()`, so it assumes blocking send semantics or controller/client callbacks that complete before return; if both channels are absent probe returns `-EPROBE_DEFER`; `mbox_test_ioremap()` has a fallback plain `ioremap()` path for `-EBUSY` resources.

## `sources/bpf-next/drivers/mailbox/mailbox-th1520.c`
- Purpose: T-Head TH1520 inter-CPU mailbox controller for four CPU endpoints with 28-byte payloads plus an ACK word.
- Important symbols/config: per-channel `th1520_mbox_con_priv` tracks local/remote MMIO windows and target CPU index; `TH_1520_MBOX_INFO0..INFO6` carry payload, `INFO7` carries ACK magic `0xdeadbeaf`; `TH_1520_MBOX_GEN_RX_DATA` and `TH_1520_MBOX_GEN_TX_ACK` trigger remote interrupts.
- Core flow: `send_data` writes payload to remote INFO registers and sets remote GEN RX bit; shared IRQ handler reads the current CPU status register, clears channel status, handles either inbound payload (`INFO0 != 0`) or inbound ACK (`INFO7 == ACK_MAGIC`), then calls `mbox_chan_received_data()` or `mbox_chan_txdone()`.
- Dependencies/integration: clocks are bulk-enabled at probe and managed across runtime/system PM; DT resources must provide one `local` and three `remote-icu*` windows, with `remote-icu0` requiring a hardcoded `0x4000` offset quirk; controller uses mailbox TX-done IRQ mode.
- Risks/study notes: `.startup()` requests the shared IRQ per channel and `.shutdown()` frees it manually; comments justify mixing devm-managed controller lifetime with manual shared IRQ handling; channel 0 is rejected in `xlate()` because it would target the local CPU itself.

## `sources/bpf-next/drivers/mailbox/mailbox-xgene-slimpro.c`
- Purpose: APM X-Gene SlimPRO mailbox controller with up to 8 independent doorbell-style channels, each with its own IRQ.
- Important symbols/config: each `slimpro_mbox_chan` has channel-local register base, IRQ, and a 3-word RX buffer; `REG_DB_*` registers model IN/OUT payload words and status/mask bits for ACK and message-available.
- Core flow: `send_data` writes 3 words to `DOUT0/DOUT1/OUT`; IRQ handler checks ACK status first and calls `mbox_chan_txdone()`, then checks message-available, reads 3 words into `rx_msg`, clears status, and calls `mbox_chan_received_data()`.
- Dependencies/integration: probe ioremaps one register block and slices it into `MBOX_REG_SET_OFFSET` windows per channel; works with both OF and ACPI (`APMC0D01`); controller uses framework TX-done IRQ mode.
- Risks/study notes: startup uses `devm_request_irq()` per channel and shutdown uses `devm_free_irq()`; controller channel count equals the number of successfully discovered IRQs, so missing later IRQs truncate exposed channels.

## `sources/bpf-next/drivers/mailbox/mailbox.c`
- Purpose: generic Linux mailbox core shared by all controller drivers and clients in this subset.
- Important symbols/config: maintains global controller list `mbox_cons`; each `mbox_chan` has a fixed-length TX ring (`msg_data`, `msg_free`, `msg_count`), `active_req`, completion for blocking sends, and `txdone_method` selected as IRQ, polling, or client ACK.
- Core flow: `mbox_send_message()` enqueues a pointer, `msg_submit()` calls optional client `tx_prepare()` then controller `send_data()`, and completion advances via `mbox_chan_txdone()`, `mbox_client_txdone()`, polling `last_tx_done()`, or controller `flush()`. `tx_tick()` clears `active_req`, submits the next queued message, invokes client `tx_done()`, and completes blocking waits.
- Dependencies/integration: `mbox_request_channel()` resolves `mboxes` references through fwnode/OF translators, binds an `mbox_client`, calls controller `.startup()`, and increments the controller module refcount; `mbox_controller_register()` initializes channel locks/timers and provides default index-based FW translation when none is supplied.
- Risks/study notes: the core never copies client messages, it only queues pointers, so payload storage must outlive transmission until `tx_done()`; `mbox_free_channel()` drops queued messages silently; poll-based controllers must supply `last_tx_done`; client ACK mode is auto-selected when the controller is poll-based and the client advertises `knows_txdone`.

## `sources/bpf-next/drivers/mailbox/mtk-adsp-mailbox.c`
- Purpose: MediaTek ADSP mailbox controller exposing one channel backed by simple set/clear registers and a threaded RX IRQ.
- Important symbols/config: `mtk_adsp_mbox_cfg` defines SoC-specific register offsets (`set_in`, `set_out`, `clr_in`, `clr_out`) for MT8186 and MT8195; `last_tx_done` returns true when `set_in` reads back as zero.
- Core flow: threaded IRQ top-half reads `set_out`, clears it via `clr_out`, then wakes the threaded handler; thread callback calls `mbox_chan_received_data(chan, NULL)`; `send_data` writes one 32-bit message to `set_in`; startup/shutdown clear both IN and OUT mailboxes.
- Dependencies/integration: DT translation ignores phandle args and always returns the only channel; controller uses framework polling for TX completion plus threaded IRQ for RX notifications.
- Risks/study notes: RX callbacks receive no payload, so clients must infer content from shared state elsewhere; only one channel is exposed regardless of phandle arguments.

## `sources/bpf-next/drivers/mailbox/mtk-cmdq-mailbox.c`
- Purpose: MediaTek CMDQ/GCE mailbox controller that schedules DMA-backed command packets onto hardware threads, using the mailbox framework as a submission/completion transport.
- Important symbols/config: `cmdq_thread` models one GCE thread and its busy task list; `cmdq_task` wraps a submitted `cmdq_pkt`; `gce_plat` captures per-SoC thread count, address shift, optional MMInfra offset, VM support, and clock topology; controller uses ACK-driven completion (`txdone_irq=false`, `txdone_poll=false`).
- Core flow: `cmdq_mbox_send_data()` creates a `cmdq_task`, resets or suspends the hardware thread, programs current/end PC, optionally patches the prior task’s final instruction to `CMDQ_JUMP_BY_PA`, resumes execution, and appends the task to `task_busy_list`; IRQ handler walks finished/error tasks, emits `mbox_chan_received_data()` with `cmdq_cb_data`, and disables idle threads.
- Dependencies/integration: tightly coupled to `linux/mailbox/mtk-cmdq-mailbox.h`, DMA-coherent command buffers, runtime PM, multiple clocks, and SoC-specific register layout/VM setup; `cmdq_xlate()` uses phandle args `[thread, priority]`.
- Risks/study notes: task lifetime depends on DMA buffer validity and precise PC/end address math; suspend/resume warns if tasks are still active; shutdown/flush paths may complete pending tasks with `-ECONNABORTED`, and error IRQ handling rewinds execution to the current task before resuming.

## `sources/bpf-next/drivers/mailbox/mtk-gpueb-mailbox.c`
- Purpose: MediaTek GPUEB mailbox controller for MT8196-class SoCs, exposing multiple fixed-layout channels with asymmetric TX/RX data windows.
- Important symbols/config: channel descriptors (`mtk_gpueb_mbox_chan_desc`) define per-channel name, number, TX/RX offsets, and lengths; runtime channel state uses `atomic_t rx_status` with `GPUEB_MBOX_FULL` and `GPUEB_MBOX_BLOCKED`; maximum RX copy size is 32 bytes.
- Core flow: `send_data` rejects sends if `rx_status` is nonzero, writes 32-bit words directly to channel TX MMIO, and raises the channel IRQ bit; shared threaded IRQ path atomically marks a channel full, copies RX data from MMIO, clears IRQ, calls `mbox_chan_received_data()`, then releases the channel back to zero.
- Dependencies/integration: one shared IRQ and one shared clock are requested per active channel at startup/shutdown; controller uses TX polling against `GPUEB_MBOX_CTL_TX_STS`; DT match currently provides one 12-channel MT8196 variant.
- Risks/study notes: startup enables the clock per channel and requests the same shared IRQ multiple times with different `dev_id`; RX-side atomic state doubles as a send-side busy gate, so inbound traffic can transiently block TX.

## `sources/bpf-next/drivers/mailbox/mtk-vcp-mailbox.c`
- Purpose: MediaTek VCP mailbox controller exposing one channel that transfers an `mtk_ipi_info` structure through a shared slot region.
- Important symbols/config: `mtk_vcp_mbox_cfg` supplies `set_in` and `clr_out` offsets; RX thread stores incoming data in `priv->ipi_recv`, which contains an allocated `msg` buffer sized to `MTK_VCP_MBOX_SLOT_MAX_SIZE`.
- Core flow: `send_data` checks that the chosen IPI bit is idle in `set_in`, bounds-checks `slot_ofs + len`, copies the payload into MMIO with `__iowrite32_copy`, then sets the IPI bit; threaded IRQ reads `clr_out` as the IRQ status, copies the full slot space out with `__ioread32_copy`, calls `mbox_chan_received_data()`, then clears the IRQ status.
- Dependencies/integration: uses polling TX completion by re-reading `set_in`; DT translation requires zero phandle args; depends on `linux/mailbox/mtk-vcp-mailbox.h` for `mtk_ipi_info` and slot size.
- Risks/study notes: `last_tx_done()` dereferences `chan->active_req` as `struct mtk_ipi_info *`, so completion polling assumes the active request pointer remains valid; RX copies the entire slot area regardless of actual message length.

## `sources/bpf-next/drivers/mailbox/omap-mailbox.c`
- Purpose: TI/Nokia OMAP/K3 mailbox controller supporting multiple FIFO pairs defined by DT child nodes, with per-channel TX/RX FIFO routing and shared interrupt registers.
- Important symbols/config: `omap_mbox_fifo` precomputes message/fifo/IRQ register offsets and interrupt bits; `omap_mbox_match_data` selects OMAP2-style or OMAP4-style IRQ register layout and whether the mailbox is exclusive for suspend checks; child nodes provide `ti,mbox-tx`, `ti,mbox-rx`, and optional `ti,mbox-send-noirq`.
- Core flow: startup requests a shared threaded IRQ, optionally switches the framework channel to ACK mode for `send_no_irq`, and enables RX IRQs; send path either writes normally and waits for TX-ready IRQs, or uses the `send_no_irq` special case that self-acks RX state inline; IRQ thread drains RX FIFO and/or handles TX-ready by calling `mbox_chan_txdone()`.
- Dependencies/integration: runtime PM gates controller access; OF translation uses a phandle argument that points to a child mailbox node name rather than a numeric index; controller advertises `txdone_irq=true` even though the hardware signal is effectively “TX FIFO not full.”
- Risks/study notes: DT child parsing fully defines channel topology, so misdescribed FIFO/user IDs break register mapping; suspend refuses to proceed on exclusive mailbox variants if unread RX messages remain; `send_no_irq` directly manipulates RX-side state and is clearly a hardware-specific workaround path.

## `sources/bpf-next/drivers/mailbox/pcc.c`
- Purpose: ACPI PCC mailbox controller implementing Platform Communication Channel transport over ACPI PCCT-described shared memory plus doorbell/interrupt registers.
- Important symbols/config: `pcc_chan_info` wraps the exported `pcc_mbox_chan` with parsed doorbell, ACK, command-complete, command-update, and error-status register descriptors; ACPI subspace type determines which register blocks exist and how command completion is interpreted.
- Core flow: module init parses PCCT to count valid subspaces, creates a synthetic platform device, then probe walks PCCT entries again to fill `chan_info`; `pcc_send_data()` updates the command-complete register and rings the doorbell; IRQ path ACKs the platform interrupt, checks command completion and error bits, emits `mbox_chan_received_data(NULL)` plus `mbox_chan_txdone()`, and for slave subspaces optionally rings the doorbell back after setting completion.
- Dependencies/integration: heavy ACPI dependency (`acpi_get_table`, `acpi_register_gsi`, GAS reads/writes, shared memory ioremap); clients use exported `pcc_mbox_request_channel()`/`pcc_mbox_free_channel()` rather than generic OF lookup to obtain a `pcc_mbox_chan` with direct shared-memory metadata.
- Risks/study notes: shared-memory mapping happens per client request and is unmapped on free; controller registration is unmanaged (`mbox_controller_register()`); shared level-triggered platform IRQs require an ACK register, enforced during parsing.

## `sources/bpf-next/drivers/mailbox/pl320-ipc.c`
- Purpose: ARM PL320 IPC support implemented as a standalone AMBA driver with exported synchronous transmit and notifier-based receive APIs, not via the generic mailbox framework.
- Important symbols/config: global state includes `ipc_base`, one IRQ, a mutex for TX mailbox 1, a completion for blocking transmit, and an atomic notifier chain for RX mailbox 2.
- Core flow: `pl320_ipc_transmit()` serializes callers, writes seven data registers plus SEND, waits up to 1 second for IRQ completion, then reads back the response; IRQ handler completes TX requests for mailbox 1 and dispatches RX mailbox 2 messages through `atomic_notifier_call_chain(data[0], data + 1)`.
- Dependencies/integration: AMBA probe manually `ioremap()`s the resource, configures mailbox sources/destinations/masks, and exports three symbols: transmit, notifier register, notifier unregister.
- Risks/study notes: no remove path or managed cleanup is visible here; the API is process-global and singleton, so only one PL320 instance is realistically supported by this code.

## `sources/bpf-next/drivers/mailbox/platform_mhu.c`
- Purpose: platform mailbox controller for a 3-channel MHU-style block with separate RX and TX register windows per security/low-power/high-priority lane.
- Important symbols/config: each `platform_mhu_link` stores one IRQ and paired `tx_reg`/`rx_reg`; channels map to offsets `MHU_SEC_OFFSET`, `MHU_LP_OFFSET`, and `MHU_HP_OFFSET`, with TX windows at `+TX_REG_OFFSET`.
- Core flow: RX IRQ reads `INTR_STAT`, passes the raw 32-bit value upward via `mbox_chan_received_data()`, then clears the same bits; TX send writes the caller’s 32-bit value to `INTR_SET`; `last_tx_done` polls for zero in TX `INTR_STAT`.
- Dependencies/integration: startup clears any pending TX status and requests a shared IRQ per channel; controller uses polling for TX completion.
- Risks/study notes: payload type is just a bitmask pointer to stack/local caller data; the controller exposes exactly three channels and assumes matching IRQ resources exist for all.

## `sources/bpf-next/drivers/mailbox/qcom-apcs-ipc-mailbox.c`
- Purpose: Qualcomm APCS IPC mailbox controller exposing 32 one-bit trigger channels backed by a single APCS register write.
- Important symbols/config: `qcom_apcs_ipc_data` supplies the register offset and optional companion clock-controller child name per compatible; each channel’s `con_priv` is just its bit index.
- Core flow: `send_data` ignores caller payload and writes `BIT(idx)` to the selected APCS IPC register via regmap; there is no RX path, startup, shutdown, or TX completion handling.
- Dependencies/integration: probe ioremaps the APCS block into a regmap, registers the mailbox controller, and optionally instantiates a child platform clock controller below `"clock-controller"` using `platform_device_register_full()`.
- Risks/study notes: this is pure signal generation, so clients must treat channels as fire-and-forget; channel namespace is fixed at 32 bits regardless of SoC; remove only unregisters the optional clock device.

## `sources/bpf-next/drivers/mailbox/qcom-cpucp-mbox.c`
- Purpose: Qualcomm APSS<->CPUCP mailbox controller with 3 channels, separate TX/RX register banks, and per-channel enable bits in shared RX state.
- Important symbols/config: supported channels are fixed by `APSS_CPUCP_IPC_CHAN_SUPPORTED=3`; RX status, clear, enable, and map are 64-bit registers; per-channel payload is read/written from `*_MBOX_CMD(i) + 0x4`.
- Core flow: probe disables all RX channels, clears state, zeroes the map, requests one IRQ, then writes a full 64-bit receive-command mask; IRQ handler scans set bits in RX status, reads one 32-bit value per channel, calls `mbox_chan_received_data()` while holding the channel lock if a client is bound, and clears the handled bit.
- Dependencies/integration: startup/shutdown toggle the RX enable bit for a channel; no TX completion mode is advertised, so sends are asynchronous single-register writes.
- Risks/study notes: receive path intentionally serializes against `chan->cl` changes with the framework lock; payload width is only the one command word at offset `0x4`, despite 64-bit RX status bookkeeping.

## `sources/bpf-next/drivers/mailbox/qcom-ipcc.c`
- Purpose: Qualcomm IPCC driver combining an IRQ domain for inbound client/signal interrupts with an optional mailbox controller for outbound signal generation.
- Important symbols/config: hardware IDs pack `client_id` and `signal_id` into one 32-bit hwirq; mailbox channel state is `qcom_ipcc_chan_info { client_id, signal_id }`; mailbox channels are pre-sized by scanning all DT nodes referencing this controller in `mboxes`.
- Core flow: mailbox send composes the hwirq and writes it to `IPCC_REG_SEND_ID`; summary IRQ repeatedly reads `IPCC_REG_RECV_ID`, maps each pending hwirq into a Linux IRQ, clears it in hardware, and dispatches `generic_handle_irq()`; irqchip mask/unmask writes to the per-signal enable/disable registers.
- Dependencies/integration: DT interrupt spec is 3 cells (`client_id`, `signal_id`, IRQ type); mailbox phandle spec is 2 cells (`client_id`, `signal_id`); driver owns its own tree IRQ domain and also registers as a mailbox controller when at least one mailbox client exists.
- Risks/study notes: mailbox channels are allocated dynamically and marked busy by storing `con_priv`; `shutdown` just clears `con_priv`; probe disables firmware’s `CLEAR_ON_RECV_RD` mode to avoid destructive reads while draining multiple pending interrupts.

## `sources/bpf-next/drivers/mailbox/riscv-sbi-mpxy-mbox.c`
- Purpose: RISC-V SBI MPXY mailbox controller exposing SBI Message Proxy channels, with RPMI protocol awareness, per-CPU shared memory, optional notification events, and optional MSI-backed delivery.
- Important symbols/config: per-CPU `mpxy_local` owns shared memory registered with the SBI MPXY extension; `mpxy_mbox_channel` caches standard channel attrs, RPMI attrs, notification buffer, optional MSI mapping, and started state; firmware translation matches `(channel_id, msg_proto_id)`.
- Core flow: probe ensures the SBI extension exists, obtains shared-memory size, installs a CPU hotplug setup callback to allocate/register per-CPU shmem, enumerates channel IDs via SBI, reads channel attributes, optionally allocates platform MSIs, then registers the mailbox controller. Send path only supports RPMI by translating mailbox requests into SBI send-with/without-response calls. Notification delivery is either explicit via `.peek_data()` or threaded IRQ via per-channel MSI.
- Dependencies/integration: depends on SBI extension IDs, RPMI mailbox message definitions, RISC-V IMSIC/platform MSI infrastructure, and either OF or ACPI discovery (`RSCV0005`); controller uses neither framework polling nor framework TX IRQ completion because response-based protocols handle completion internally.
- Risks/study notes: shared memory is initialized once globally and intentionally never torn down on CPU power-down; notification parsing loop condition `while (pos < events_data_len && (events_data_len - pos) <= sizeof(*event))` looks suspicious because it advances only when the remaining size is at most a header; channel support is protocol-specific, with non-RPMI send requests returning `-EOPNOTSUPP`.

## `sources/bpf-next/drivers/mailbox/rockchip-mailbox.c`
- Purpose: Rockchip mailbox controller for RK3368-class hardware, moving `rockchip_mbox_msg { cmd, rx_size }` objects between CPU and MCU across 4 channels.
- Important symbols/config: separate A2B and B2A command/data register pairs per channel; each runtime channel stores the last outstanding `rockchip_mbox_msg *`; buffer size is derived from the MMIO resource span divided across channels and directions.
- Core flow: send caches the caller’s message pointer, writes command and expected RX size to A2B registers, and relies on B2A IRQs for completion; IRQ top-half matches status bit to the specific channel IRQ and wakes the threaded handler; thread callback returns the original `msg` pointer through `mbox_chan_received_data()` and clears the per-channel outstanding pointer.
- Dependencies/integration: probe enables `pclk_mailbox`, requests one threaded IRQ per channel, and registers a 4-channel mailbox controller using TX-done IRQ mode.
- Risks/study notes: `rockchip_mbox_send_data()` uses `struct rockchip_mbox_chan *chans = mb->chans` and then always indexes `chans->idx`, which is the first channel’s index, so the code as shown appears to ignore the actual `chan` argument when selecting a channel; completion passes the original message pointer back rather than newly read RX data.

## `sources/bpf-next/drivers/mailbox/sprd-mailbox.c`
- Purpose: Unisoc/Spreadtrum mailbox controller using a dedicated inbox for TX and one or two outboxes for RX, with revision-specific channel count and FIFO status handling.
- Important symbols/config: `sprd_mbox_info` selects revision R1/R2 and optional supplementary outbox ID; TX messages are always two 32-bit words plus a target ID; outbox FIFO depth is discovered from hardware; R1 exposes 8 channels, R2 exposes 16.
- Core flow: `send_data` writes two words to inbox message registers, writes the channel ID, and triggers TX; inbox ISR examines delivery/busy bits to determine when remote fetch completed and calls `mbox_chan_txdone()`; outbox ISR drains queued messages, looks up `priv->chan[id]`, and forwards the two-word array through `mbox_chan_received_data()`.
- Dependencies/integration: startup reference-counts users and globally enables/disables inbox/outbox interrupts on first open/last close; optional supplementary outbox IRQ maps to another outbox base at `supp_id * 0x1000`; controller uses TX-done IRQ mode and also implements `flush()` by polling busy bits.
- Risks/study notes: outbox receive path drops messages if no client is bound to the addressed channel; startup/shutdown are global side-effecting operations across all channels, not per-channel masks; R2 uses different overflow/delivery register semantics than R1.

## `sources/bpf-next/drivers/mailbox/stm32-ipcc.c`
- Purpose: STM32 inter-processor communication controller exposing one mailbox channel per hardware IPCC lane, with separate RX and TX IRQ lines and per-processor register views.
- Important symbols/config: proc-local registers are at `reg_base + proc_id * IPCC_PROC_OFFST`; channel count comes from `IPCC_HWCFGR`; RX occupancy bits are low 16 bits and TX-free bits are high 16 bits in the same mask register.
- Core flow: startup enables the clock and unmasks RX occupancy interrupts for the channel; send marks the TX channel occupied in `XSCR` and unmasks the corresponding TX-free interrupt; RX IRQ scans unmasked occupied channels from the remote processor view, calls `mbox_chan_received_data(NULL)`, and acknowledges via `XSCR`; TX IRQ scans unmasked free channels, masks them again, and calls `mbox_chan_txdone()`.
- Dependencies/integration: DT requires `st,proc-id`, named IRQs `rx` and `tx`, and optional `wakeup-source`; probe enables the clock, initializes masks/interrupt enables, registers both threaded IRQs, and then registers a TX-done-IRQ mailbox controller.
- Risks/study notes: payload-less design means clients communicate out-of-band; suspend/resume only save/restore `XMR` and `XCR`; clock is enabled at probe for discovery then disabled, and later reference-counted per channel startup/shutdown.

## `sources/bpf-next/drivers/mailbox/sun6i-msgbox.c`
- Purpose: Allwinner sun6i/sun8i/sun9i/sun50i message-box controller with 8 fixed channels, remote/local IRQ status snooping, and firmware-defined channel direction.
- Important symbols/config: direction bits live in `CTRL_REG(n)` (`CTRL_RX`, `CTRL_TX`); RX/TX IRQ bits interleave in local/remote IRQ registers; controller stores only a backpointer in `con_priv` and derives channel number from channel array position.
- Core flow: send writes one 32-bit word to the per-channel message register and depends on the remote side to clear its RX IRQ when the FIFO is emptied; `last_tx_done()` polls remote RX IRQ status to decide whether the peer has actually consumed the message; local IRQ handler drains RX FIFOs for enabled channels and forwards each 32-bit word via `mbox_chan_received_data()`.
- Dependencies/integration: probe enables the clock, deasserts reset once, maps MMIO, disables all local IRQs, requests the one IRQ, and registers a poll-based controller with `peek_data`; startup only enables RX IRQs on channels already configured as RX by firmware.
- Risks/study notes: the driver explicitly does not program channel direction and does not reassert reset on failure/remove because firmware or secure world may share the block; TX uses a warning rather than hard failure if a channel is misconfigured directionally.
