## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_gyro.c`
Implements the IIO gyroscope frontend for ICM-42600-class parts: channel layout, buffered scan format, direct raw reads, scale/ODR/calibration-bias controls, FIFO parsing, and device registration. Key symbols are `inv_icm42600_gyro_channels`, scale/ODR tables, `inv_icm42600_gyro_update_scan_mode()`, offset packing in `inv_icm42600_gyro_{read,write}_offset()`, and `inv_icm42600_gyro_parse_fifo()`; it depends on core config helpers, temp support, buffer helpers, `regmap`, runtime PM, and `inv_sensors_timestamp`, and a visible risk is `gyro_init()` seeding timestamp period from `st->conf.accel.odr` instead of gyro ODR plus tricky shared-register nibble packing for bias registers.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_i2c.c`
Thin transport binding for ICM-42600 over I2C: validates adapter capability, builds an I2C regmap, applies I2C-specific bus register programming, and hands off to `inv_icm42600_core_probe()`. Important pieces are `inv_icm42600_i2c_bus_setup()`, the `i2c_device_id`/OF match tables, and module registration; it integrates by disabling conflicting interface modes and selecting chip enums from match data, with the notable quirk that the first `INTF_CONFIG6` write intentionally ignores its return value due to documented ACK/filter behavior.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_spi.c`
SPI transport twin of the I2C driver, creating the SPI regmap, applying SPI-specific interface/slew configuration, and delegating discovery to the shared core probe path. The main symbols are `inv_icm42600_spi_bus_setup()`, the SPI/OF ID tables, and `module_spi_driver()`; integration is straightforward, but study the bus setup because it explicitly enables I3C-related bits, changes slew rates, and disables I2C, so transport assumptions live here rather than in core code.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_temp.c`
Provides direct temperature reads and IIO conversion metadata for the 42600 driver. `inv_icm42600_temp_read()` runtime-resumes the device, enables temp via `inv_icm42600_set_temp_conf()`, reads `INV_ICM42600_REG_TEMP_DATA`, and treats `INV_ICM42600_DATA_INVALID` as `-EBUSY`; the exported `inv_icm42600_temp_read_raw()` exposes raw, scale, and offset, so the file’s role is a small reusable helper used by gyro-side channel dispatch.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_temp.h`
Header-only temperature channel contract for the 42600 family. `INV_ICM42600_TEMP_CHAN()` standardizes the IIO temp channel descriptor and `inv_icm42600_temp_read_raw()` is the only exported helper; integration-wise this keeps temp wiring shared across sensor frontends, and the visible detail to retain is the 16-bit signed scan type without explicit endianness override here.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/Kconfig`
Build-time configuration for the newer ICM-456xx driver family. `INV_ICM45600` is the common core symbol selected by transport drivers, while `INV_ICM45600_{I2C,SPI,I3C}` pull in the relevant `REGMAP_*` backend and advertise supported chips/modules; integration role is purely Kconfig plumbing, with no hidden policy beyond transport gating and shared IIO buffer/timestamp dependencies.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/Makefile`
Object composition for the ICM-45600 driver set. It builds a shared core module (`inv-icm45600.o` with core, buffer, gyro, accel) plus separate transport modules for I2C/SPI/I3C; study notes are mainly linkage-oriented, since symbol export/import namespaces in the C files rely on this split.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600.h`
Primary ABI/internal contract header for the ICM-456xx family: register map, enums for modes/FS/ODR, state structs, chip descriptors, temp-channel macro, and exported helper prototypes. Important symbols include `struct inv_icm45600_state`, `struct inv_icm45600_sensor_state`, the virtual 16-bit register scheme (`BANK|ADDR`), FIFO/interrupt/power macros, and exported chip-info/scale tables; it defines the integration surface between transport, core, buffer, accel, and gyro code, with the main study point being mixed direct vs indirect register addressing and pervasive little-endian sensor data.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_accel.c`
Accelerometer IIO frontend for ICM-456xx: channel definitions, scan masks, direct reads, scale/ODR/bias handling, watermark ops, FIFO parsing, and registration. Key symbols are the scale tables, `inv_icm45600_accel_update_scan_mode()`, `_inv_icm45600_accel_{read_sensor,write_odr}()`, offset conversion helpers, and `inv_icm45600_accel_parse_fifo()`; it depends on core config setters, the shared buffer layer, runtime PM, and timestamp helpers, and visible risks are brittle pointer-equality checks to distinguish scale-table variants plus the need to verify the signed/micro-unit bias math against hardware docs.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_buffer.c`
Central FIFO orchestration for ICM-456xx: packet decoding, effective FIFO period/watermark calculation, IIO buffer lifecycle hooks, FIFO reads/parsing, and flush support. Important pieces are `inv_icm45600_fifo_decode_packet()`, `inv_icm45600_buffer_set_fifo_en()`, watermark math in `inv_icm45600_buffer_update_watermark()`, and the `preenable/postenable/predisable/postdisable` ops; it integrates both accel and gyro IIO devices with shared hardware FIFO/timestamps, and the main risks to study are that `buffer_set_fifo_en()` appears to write a boolean into a two-bit sensor mask and that `buffer_fifo_read()` assumes a fixed two-sensor packet size while decode supports smaller one-sensor packets.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_buffer.h`
Shared FIFO state/types/prototypes for ICM-456xx. It defines sensor-enable bits, `struct inv_icm45600_fifo`, packed `struct inv_icm45600_fifo_sensor_data`, the invalid-sample sentinel and validator, plus the buffer API used by core/gyro/accel; the key study note is that this header is the contract that makes the whole dual-IIO-device FIFO model coherent.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_core.c`
Main chip-management layer for ICM-456xx: custom virtual-reg regmap bus, chip tables/default configs, power/config setters, probe/setup, IRQ handling, runtime/system PM, and shared temperature reads. Important symbols are `inv_icm45600_{ireg_read,ireg_write}()`, `inv_icm45600_set_{accel,gyro}_conf()`, `inv_icm45600_core_probe()`, PM ops export, and per-chip `inv_icm45600_chip_info` objects; it integrates every transport with common register semantics and dual accel/gyro subdevices, with visible risks including proceeding after a valid-but-unexpected `WHOAMI`, using host timestamps while FIFO packets also carry timestamp fields, and subtle mode coercion based on ODR thresholds.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_gyro.c`
Gyroscope counterpart to the accel frontend: IIO channel definitions, direct sensor reads, scale/ODR/bias control, hwfifo controls, registration, and FIFO parsing. Key symbols are the two gyro scale tables, `inv_icm45600_gyro_update_scan_mode()`, `_inv_icm45600_gyro_write_odr()`, offset conversion helpers using 14-bit USER registers, and `inv_icm45600_gyro_parse_fifo()`; integration mirrors accel closely, and study should focus on the same pointer-equality FS handling and calibration-range math.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_i2c.c`
I2C transport binding for ICM-456xx. It validates SMBus block support, fetches a `struct inv_icm45600_chip_info *` from match data, creates an 8-bit regmap, and calls `inv_icm45600_core_probe(regmap, chip_info, true, NULL)`; integration is intentionally minimal, and unlike the older 42600 transport there is no explicit bus-setup register sequence here.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_i3c.c`
I3C transport binding that differs from I2C/SPI by probing chip variant via runtime `WHOAMI` rather than static match data. Important symbols are the generic I3C ID table, the `i3c_chip_info[]` lookup list, and `inv_icm45600_i3c_probe()`; integration uses `reset=false` in core probe, so study should confirm that skipping reset and relying on pre-read `WHOAMI` is correct for all I3C-attached parts.

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_spi.c`
SPI transport binding for ICM-456xx. It selects chip info from SPI/OF match data, creates an 8-bit SPI regmap, applies `inv_icm45600_spi_bus_setup()` to tune SPI slew rate, and then calls the common core probe with reset enabled; its main role is transport-specific electrical setup plus module identity.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/Kconfig`
Kconfig for the legacy MPU6050/6500/ICM206xx family driver. `INV_MPU6050_IIO` is the shared core symbol, while `INV_MPU6050_{I2C,SPI}` select the common code and transport regmap support; note the extra `I2C_MUX` dependency on the I2C variant because this driver can expose the sensor’s auxiliary bus.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/Makefile`
Build rules for the legacy MPU driver family. The common module aggregates core, ring, trigger, aux, and magnetometer support, while transport modules add I2C+ACPI or SPI glue; this split matches the exported namespace `IIO_MPU6050` used across files.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_acpi.c`
ACPI quirk/support layer used only on ACPI-enabled builds to create an auxiliary I2C client behind the sensor’s mux. Key logic is DMI matching for Asus T100, `CNF0` package parsing, fallback extraction of primary/secondary I2C addresses from ACPI resources, and `inv_mpu_acpi_create_mux_client()`; integration is with the mux created by the I2C transport, and the risk surface is high because board-specific AML/package assumptions and name-string rewriting are inherently fragile.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_aux.c`
Implements the chip’s auxiliary I2C-master engine used for external sensors, especially the AKM magnetometer. Core symbols are `inv_mpu_i2c_master_xfer()`, `inv_mpu_aux_init()`, and the exported `inv_mpu_aux_{read,write}()` helpers; integration relies on SLV0-only transfers, temporary sample-rate changes, and status/NACK checks, with the main risk being the synchronous sleep-based transfer model and register restoration paths during failures.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_aux.h`
Minimal header exporting aux-bus helpers to the magnetometer code. It depends only on `inv_mpu_iio.h`, so its integration role is to keep low-level auxiliary bus operations separate from magnetometer policy.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_core.c`
Large shared core for the MPU6050/6500/ICM206xx line: per-chip register/config tables, power sequencing, raw channel reads/writes, scale handling, FIFO-rate sysfs, wake-on-motion events, channel/scan-mask definitions, probe, and PM. Important symbols include `hw_info[]`, `inv_mpu6050_switch_engine()`, `inv_mpu6050_read_raw()/write_raw()`, WoM helpers, `inv_mpu6050_init_config()`, and `inv_mpu_core_probe()`; it integrates transport, FIFO/trigger, magnetometer, runtime PM, and legacy sysfs ABI, with notable risks around permissive WHOAMI mismatch handling, legacy/deprecated matrix attrs, and the complexity of keeping power/FIFO/WoM state transitions consistent.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_i2c.c`
I2C transport and auxiliary-bus exposure for the legacy driver. It resolves chip type from OF/match/id, builds an I2C regmap, calls `inv_mpu_core_probe()`, optionally enables bypass for the aux bus, creates an `i2c_mux_core`, and may spawn an ACPI-described secondary client; the key study point is the interaction between `magn_disabled`, `i2c-gate` firmware nodes, internal magnetometer support, and externally exposed aux-bus devices.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_iio.h`
Main internal header for the legacy family. It defines register maps, chip enums, cached config/state structures, scan indices, constants/macros for power/FIFO/interrupt behavior, and the exported APIs that stitch core, ring, trigger, aux, and transport files together; watch the dense bitfield-based `chip_config` and the mixture of legacy platform-data orientation with newer `iio_mount_matrix`.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_magn.c`
AKM magnetometer support for MPU9150/9250/9255 using the aux I2C master. It probes/reset/configures the external magnetometer, derives per-axis scale factors from fuse ROM (`ASA`), sets up periodic SLV transfers, handles orientation remapping, and exposes raw reads; integration is tightly coupled to `inv_mpu_aux_*()` and the core’s scan/channel tables, with risks around hard-coded AKM protocol assumptions, max-50Hz rate limiting, and string-based orientation negation logic.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_magn.h`
Small header for magnetometer helpers plus inline scale reporting. `inv_mpu_magn_get_scale()` returns per-axis micro-Gauss coefficients from cached `magn_raw_to_gauss[]`, making this file the ABI bridge between magnetometer setup code and IIO raw/scale callbacks.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_ring.c`
Threaded-buffer FIFO reader for the legacy family. `inv_mpu6050_read_fifo()` computes enabled-sensor sample width, reads FIFO count/data, detects near-overflow, advances the timestamp model, skips initial invalid samples, and pushes packed samples to IIO; it integrates with trigger setup and `inv_mpu6050_prepare_fifo()`, and the key risks are overflow-recovery heuristics and dependence on `st->data` being sized to worst-case FIFO depth.

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_spi.c`
SPI transport driver for the legacy family. It resolves chip type from SPI/OF/ACPI IDs, creates the SPI regmap, disables the on-chip I2C interface via `inv_mpu_i2c_disable()`, and delegates to `inv_mpu_core_probe()`; the file is mostly glue, with the transport-specific detail being how different chip variants disable I2C (`i2c_if` register vs `USER_CTRL` bit).
