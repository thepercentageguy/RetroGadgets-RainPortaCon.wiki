With the Rain PortaCon, you don't work with `gdt`. Instead, you work with a custom `os` table, this is for security reasons (i.e. to avoid apps erasing the storage without special permissions).

Examples:
- `gdt.VideoChip0:Clear(color.black)` becomes `os.mainScreen:Clear(color.black)`
- `gdt.VideoChip1:Clear(color.black)` becomes `os.btn.vc:Clear(color.black)`

Direct access to things like storage aren't allowed for security reasons, however users can give programs the permission to access these things.

