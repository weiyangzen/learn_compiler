# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp.c

Source group: `group-002739-7714c6e2729e`
Grouped report: `Docs/researches/groups/group-002739-7714c6e2729e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp.c`
- Purpose: core ath12k data-path bring-up/teardown code. It handles peer RX/TID setup, SRNG allocation and MSI wiring, TX bank profiles, link-descriptor pools, cookie-converter/SPT setup, REO LUT allocation, and per-pdev DP allocation.
- Important symbols: `ath12k_dp_peer_setup()/cleanup()`, `ath12k_dp_srng_setup()`, `ath12k_dp_link_desc_setup()/cleanup()`, `ath12k_dp_cc_init()/cleanup()`, `ath12k_dp_setup()/cleanup()`, `ath12k_dp_vdev_tx_attach()`, and the bank-profile helpers. The cookie/SPT logic is centered on `ath12k_dp_cc_cookie_gen()`, `ath12k_dp_get_rx_desc()`, and `ath12k_dp_get_tx_desc()`.
- Dependencies/config: depends on HAL/HIF/WMI helpers for ring setup and CMEM programming, and on DP arch ops for RX queue/TID work. Many sizes come from `ab->profile_param->dp_params` and `ab->hw_params`.
- Integration role: this is the common DP lifecycle implementation behind `ath12k_dp_cmn_device_init()/deinit()` and per-vdev/per-peer attach paths. It establishes the DMA-visible ring and descriptor infrastructure that the HTT and RX/TX paths use later.
- Risks/study notes: visible failure-path hazards exist. `ath12k_dp_setup()` has an inline `FIXME` noting `tx_status` allocations are not properly freed on one error path. `ath12k_dp_srng_setup()` allocates coherent memory before the ring-type switch and can return `-EINVAL` on an unsupported type without freeing that allocation. Locking is mixed between spinlocks, mutexes, and RCU; teardown/read-side assumptions in `dp_pdevs[]` deserve careful follow-up.
