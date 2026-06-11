# Research: sources/bpf-next/drivers/input/rmi4/rmi_f55.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f55.c`
- Purpose: RMI Function 55 sensor-assignment helper used to refine the active RX/TX electrode counts for consumers like F54.
- Important symbols: `struct f55_data`; `rmi_f55_detect()` reads the short query block and optionally counts enabled receiver/transmitter assignments from Control1/2.
- Dependencies: core RMI block reads and shared `rmi_driver_data` fields `num_rx_electrodes` / `num_tx_electrodes`.
- Integration role: publishes corrected matrix dimensions to the rest of the RMI stack when physical sensor assignment masks disable channels.
- Risks: visible code initializes `cfg_num_tx_electrodes` from `num_rx_electrodes` and also stores `drv_data->num_tx_electrodes = cfg_num_rx_electrodes`, which looks like a copy/paste bug; downstream diagnostics may therefore see wrong TX dimensions until assignment parsing fixes them.
- Study notes: small file, but its shared-state updates matter because F54 consults these driver-global counts.
