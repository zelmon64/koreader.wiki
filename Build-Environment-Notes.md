# Building Prerequisites
## zlib1g:i386
### Error
> **Package zlib1g:i386 is not available, but is referred to by another package.**

### Fix

```bash
sudo dpkg --add-architecture i386
sudo apt-get update
```

### source
http://support.pitneybowes.com/SearchArticles/VFP06_KnowledgeWithSidebarTroubleshoot?id=kA280000000PDzkCAG&popup=false&lang=en_US