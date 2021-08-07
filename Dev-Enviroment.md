# Linux kernel version
HelixDB is based on `io_uring`. So a fully functional io_uring presenting kernel (>=5.8) is `required`.

# Resource limit
At least 512 KiB of locked memory is required by `glommio`. Check your limit by
```bash
ulimit -l
```
And if it's not large enough, set them by
```bash
ulimit -Hl 512
ulimit -Sl 512
```

# Flatbuffers
We need `flatc` to compile our flatbuffers schema. It is released within the [flatbuffers repo](https://github.com/google/flatbuffers/releases).

Before you start, please checkout [Cargo.toml](https://github.com/waynexia/helixdb/blob/main/protos/Cargo.toml) first to get the version
we are using.

You can either build it from source, or
```bash
# Archlinux
pacman -S flatbuffers

# Ubuntu
apt install -y flatbuffers-compiler
```
Or other commands depends on your distro.
