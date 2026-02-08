# large-address-aware

Enables the Large Address Aware (LAA) flag in the WoW 3.3.5a (12340) client executable.

## Why

By default, 32-bit Windows executables are limited to 2GB of virtual address space. On 64-bit systems, enabling the Large Address Aware flag allows the process to use up to 4GB. This reduces out-of-memory crashes in heavily modded clients or areas with many players/objects.

## Usage

After installing this mod, apply the binary patch:

```bash
mithril mod patch apply large-address-aware
```

## Notes

- The patch is applied directly to `Wow.exe` — use `mithril mod patch restore` to revert
- A clean backup of `Wow.exe` is automatically created before patching
- Designed for the clean WoW 3.3.5a (build 12340) client
- Only useful on 64-bit operating systems
