# Research: sources/bpf-next/drivers/char/ipmi/ipmb_dev_int.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmb_dev_int.c`
Userspace-facing miscdevice that turns an I2C slave IPMB endpoint into a queued request/response interface, mainly for satellite/BMC implementations that want to process IPMB traffic in userspace. Integration depends on I2C slave callbacks to build `struct ipmb_msg` requests, a bounded in-kernel request queue (`REQUEST_QUEUE_MAX_LEN`), and write support for both raw I2C and SMBus block transports. Risks/study notes: received messages are only lightly validated in-kernel (minimum length and first checksum path), queue overflow silently drops new requests, and the write path allocates a temporary `i2c_client` copy for SMBus sends.
